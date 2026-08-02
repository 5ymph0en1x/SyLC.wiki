# SyLC — Real-Time 2D→3D AI Pipeline

> **Version 5.2.0** · 1 Aug 2026  
> *Technical overview of the depth estimation, surface memory, and GPU re‑projection pipeline.*

**SyLC turns flat video into 3D — live, while it plays.**  
The engine no longer ships one depth number per pixel: it ships a **four‑channel geometry analysis**, on an inference grid that now matches the shape of your film.

---

## Visual pipeline overview

![alt](https://github.com/5ymph0en1x/SyLC/blob/main/images/pipeline_demo.jpg)

---

## The pipeline: render threads and one shared depth brain

Every visible surface (embedded preview, framepack window, projector eyes, the Glasses signal) keeps its own D3D11 resources — but geometry is computed once, by a single process‑wide service. One surface holds a renewable *leader lease* and feeds the service; every surface consumes the same immutable, versioned map. If inference falls behind the video, the previous map simply serves again — playback never notices.

![alt](https://github.com/5ymph0en1x/SyLC/blob/main/images/illu2.png)

> **Version 5.2.0** · 1 Aug 2026  
> *Technical overview of the depth estimation, surface memory, and GPU re-projection pipeline.*

**SyLC turns flat video into 3D — live, while it plays.**  
The engine no longer ships one depth number per pixel: it ships a **four-channel geometry analysis**, on an inference grid that now matches the shape of your film.

---

## The pipeline: render threads and one shared depth brain

Every visible surface (embedded preview, framepack window, projector eyes, the Glasses signal) keeps its own D3D11 resources — but geometry is computed once, by a single process‑wide service. One surface holds a renewable *leader lease* and feeds the service; every surface consumes the same immutable, versioned map. If inference falls behind the video, the previous map simply serves again — playback never notices.

| Stage | Component | Description |
|-------|-----------|-------------|
| **Source** | Decoded video frame | Y/U/V planes already live as GPU textures in SyLC's native renderer — H.264 via edge264, HEVC via avcodec. Nothing is copied at full resolution, ever. |
| **Render Threads** (GPU) | **Pass 1** – Depth‑prep shader | YUV → RGB, downscaled to the attached grid — the only pixels that ever leave the GPU, read back through a non‑blocking staging ring. Letterbox bars are cropped out here. |
| | **Upload** – Geometry texture (RG16) | Two channels come back to the GPU: effective depth and stereo *safety*. Each surface tracks the sequence number and uploads only when a newer version is published. |
| | **Pass 2+3** – Edge‑snap upsampling + DIBR warp | Disparity rebuilt from one coherent 3×3 set of exact depth texels. Thin/diagonal structures take part; snapping gated by real depth spread + image‑edge support. Fixed‑point backward warp with Jacobian visibility fills disocclusions from the background side. |
| **Shared Depth Service** (CPU) | **Motion** – Scene analysis + optical flow | Luma diff, histogram cut detector (2‑frame flash‑proof gate), dense pyramid flow estimator. Flow transports temporal state into the new frame; occluded pixels invalidated. Fork‑join parallel, bit‑exact vs single‑thread. |
| | **Neural Net** – Depth Anything V3 + confidence | ONNX Runtime, running the model and grid your preset selects. Model's own per‑pixel confidence read alongside depth; true depth converted to disparity‑like nearness (1/z). |
| | **Spatial Refine** – Clean the observation | Boundary map derived from depth edges confirmed by image edges. Raw inference smoothed *along* surfaces and never across them. Regression guard strict in both directions: error vs ground truth falls ≥8%, shot's left‑right volume survives, real surface break comes through undulled. |
| | **Stabilizer** – Layered temporal filter | Confidence‑weighted alignment onto running estimate. Per‑pixel decisions: calm pixels blend slowly, moving pixels adapt fast, boundary pixels consult 5‑frame memory via weighted median. Deadband cuts blend rate of sub‑1% model jitter to ~¼; real motion releases it in the same frame. |
| | **Geometry** – Foreground ownership | Re‑reads model's RGB input; at every ambiguous contour, decides which surface the pixel belongs to. Supported near layer may reclaim its eroded border; nothing else may. Four channels out — stabilized depth, foreground‑owned depth, stereo safety, repair strength. |
| **The Trick** (GPU) | Six texture views, swapped in place | Renderer binds synthesized planes exactly where source's left/right planes would be. Everything downstream untouched: framepack, Dual Projector, Glasses F‑SBS output, subtitles, NVENC stream to Quest. Disparity budget ramps back in over 300 ms after cuts/seeks. |

---

## Why one number per pixel was not enough

A depth model is trained to be right about surfaces, not about silhouettes. On a shot where an arm reaches toward the camera, Depth Anything keeps the core of that arm and hands its skin border back to the screen plane — so the warp splits a limb down its length.

The fix is **more channels**:

| Channel | Role |
|---------|------|
| **R – Stabilized depth** | The temporal filter’s reference, unchanged. |
| **G – Foreground‑owned depth** | Conservative proposal: a near layer supported by the image may extend into the contour it lost. |
| **B – Stereo safety** | How much parallax this pixel has earned. Unresolved pixels keep a reduced local budget instead of a confident wrong shift. |
| **A – Repair strength** | How much of this pixel is reconstruction rather than measurement — so nothing downstream mistakes one for the other. |

> The repaired arm is *repaired, not trusted*: it comes back to the foreground where it belongs, while its safety channel holds its disparity below that of a fully‑measured surface.

---

## The grid now matches the shape of your film

A square inference grid spends its resolution evenly — which, on a 2.35:1 film letterboxed into 16:9, means spending it on black bars and on vertical space the image does not use. The service now watches the luma probe for encoded bars, and after **eight agreeing observations** it certifies the content's true shape and switches to a graph exported for that rectangle.

| Content | Graph | Depth pixels | vs square |
|---------|-------|--------------|-----------|
| 16:9 (no matte) | 756 × 756 | 571 536 | — |
| 1.86:1 (flat widescreen) | 756 × 406 | 306 936 | −46 % |
| 2.00:1 | 756 × 378 | 285 768 | −50 % |
| 2.16:1 (IMAX / 70 mm) | 756 × 350 | 264 600 | −54 % |
| 2.35:1 (Scope) | 756 × 322 | 243 432 | −57 % |

A matching ladder covers 1.85 to 2.47:1 at 518 for faster presets. Detected bars are **held at convergence** — outside the depth ROI, outside diagnostics, and never given parallax of their own.

---

## Three presets — pick your trade‑off, mid‑movie

The *Depth preset* submenu trades contour fidelity against refresh rate. Switching re‑arms synthesis in a couple of seconds without stopping the film.

| Preset | Model | Grid | Performance |
|--------|-------|------|-------------|
| **Quality** (default) | DA3‑Base | 756 | 6.6 maps/s (DirectML) |
| **Balanced** | DA3‑Base | 518 | 11.9 maps/s (DirectML) |
| **Performance** | DA3‑Small | 518 | 11.8 maps/s (DirectML) |

> **Perceptual pass cost (measured):**  
> Quality 7.3 → 6.6 maps/s (−10%), Balanced 13.4 → 11.9 (−11%), Performance 15.0 → 11.8 (−21%).  
> Performance no longer buys refresh rate over Balanced on a fast GPU — both run the 518 grid, and the new stages scale with the grid rather than the model. TensorRT was not re‑measured; its 1.7–2× standing over DirectML predates this pass.

---

## What separates this from a naive converter

| Problem | SyLC's answer |
|---------|----------------|
| **Temporal stability** | Per‑frame depth aligned onto running estimate by confidence‑weighted fit. Per‑pixel blend rate driven by measured motion; depth range adapts slowly. |
| **Surface memory** | Five motion‑compensated past observations per pixel. At calm boundaries, weighted *median* picks foreground or background, never between. Real movement erases instantly. |
| **Silhouette fidelity** | Guided upsampler reads luma to decide *which side* a pixel is on, never how deep. Owned contours restore eroded limbs. |
| **Disocclusion** | Warp analyzes its own mapping (Jacobian), resolves conflicts nearest‑wins, pulls uncovered gaps from the background side with a continuous residual mask. |
| **Cut comfort** | Scene cut detected by geometry‑residual + image‑histogram test. Depth snaps instantly; disparity ramps back in over 300 ms. Seeks get the same treatment. |
| **Polarity (war story)** | Depth Anything V3 outputs *true depth* (far = large). A dedicated polarity test (near object > sky) ensures pop‑*out* not pop‑*in*. Map inverted at source. |

---

## Guarantees

- **Playback never waits for depth.**  
  GPU readback uses non‑blocking maps; a slow inference frame just means the previous map serves once more.

- **Playback never dies for 3D.**  
  Missing runtime, crashed session, device reset — every failure degrades to normal 2D playback with a notification. A watchdog disarms the mode on error.

- **Every window shows the same geometry.**  
  Preview, framepack, Glasses and both projector eyes consume one shared, versioned map. Turning the mode off detaches every live surface immediately.

- **Cuts and seeks land softly.**  
  Geometry re‑primes instantly; stereo effect eases back in over 300 ms. A short flash costs at most a brief dip in depth — never a false scene cut.

---

## Getting the depth brain, and making it fast

Models are no longer bundled: they are downloaded on demand from Hugging Face at a pinned revision — reducing the installed player from 5.3 GB to **758 MB**.

| Model | Size | Coverage |
|-------|------|----------|
| **Small** | 0.94 GB | All three presets (ten graphs: 2 squares + 8 rectangles) |
| **Base** | 3.67 GB | Maximum quality for the large model (same ten shapes) |

The inference engine probes for the fastest backend and falls down a ladder — no configuration, no NVIDIA requirement. TensorRT is an in‑app opt‑in: the player reads your GPU's compute capability, fetches the matching runtime, and downloads/publishes attested engines. Verification numerically attests each engine before trust.

| Backend | Performance |
|---------|-------------|
| **TensorRT** | In‑app opt‑in, per‑model attested engines, ~1.7–2× DirectML |
| **DirectML** | Bundled default — any DX12 GPU |
| **CPU** | Always works, reduced rate |

---

## Two dials, two debug views

- **Depth Strength** – Maximum parallax budget (default 1.5%, ceiling 3%).
- **Convergence** – Where the screen plane sits; moves the whole scene through the window.
- **Depth View (Diagnostics)** – False‑color nearness map, plus warm mask wherever the warp had to reconstruct disoccluded pixels. One status line carries: provider, refresh rate, per‑stage timings, motion, confidence, stability, certified crop, active grid, cut count.

---

## Footer

**SyLC 3D Player v5.2.0** · Depth models: Depth Anything V3 *Base* and *Small* — ten graphs each (756 and 518 squares, plus 1.85 / 2.00 / 2.20 / 2.35 rectangles), all Apache‑2.0, downloaded from a pinned Hugging Face revision. Inference by ONNX Runtime (MIT) + DirectML, with an in‑app TensorRT opt‑in. Synthesis is available on any 2D video decoded by SyLC's native pipeline, feeds every 3D output including Glasses F‑SBS, and streams to Meta Quest with zero receiver changes.

> *Because 3D still matters.*
