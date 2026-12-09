# SyLC — Real-Time 2D→3D AI Pipeline

> **Version 5.5.1** · 7 Dec 2026  
> *Technical overview of the depth estimation, shot-boundary handling, two-layer re-projection and human matte pipeline.*

**SyLC turns flat video into 3D — live, while it plays.**  
5.2.0 taught the engine to see geometry. The five releases since taught it to keep up with the film, to forget a shot the instant it ends, and — in 5.5.1 — to draw what is *behind* a subject instead of stretching what is beside it.

---

## Visual pipeline overview

![Depth estimation and stereo synthesis demonstration](https://github.com/5ymph0en1x/SyLC/blob/main/assets/pipeline_demo.jpg)

---

## Since 5.2.0 — five releases, one direction

| Release | Headline | What it means on screen |
|---------|----------|-------------------------|
| **5.2.1** · Aug 2026 | The converter keeps up with the film | 1080p H.264 sources reach the source cadence (19.5 → **24.0** depth maps/s); the first frame of a new shot no longer tears; a seek no longer costs a second of half-finished depth. |
| **5.3.0** · Aug 2026 | Both eyes agree | *Stereo Lab* checks the finished pair and makes the two eyes converge on one owner per pixel; the human matte is carried to every displayed frame instead of arriving when it can. |
| **5.3.1** · Aug 2026 | The reset at every cut is exhaustive | Cuts are judged by shape, not magnitude; a cut is recorded before its first frame is shown; VC-1 and MPEG-2 Blu-rays enter the pipeline. |
| **5.5.0** · Dec 2026 | The frames come back | On a UHD film with the matte on, 7 to 30 % of the frames were never shown. Five causes, measured one by one; the human matte becomes a one-click install. |
| **5.5.1** · Dec 2026 | The contour release | Two layers wherever the depth takes a step; HDR depth independent of the display; a real stereo film as the judge. |

---

## The pipeline: render threads, one shared depth brain, two helpers

Every visible surface (embedded preview, framepack window, projector eyes, the Glasses signal) keeps its own D3D11 resources — but geometry is computed once, by a single process-wide service. One surface holds a renewable *leader lease* and feeds the service; every surface consumes the same immutable, versioned map. If inference falls behind the video, the previous map simply serves again — playback never notices.

Two helpers joined it since 5.2.0: a **look-ahead scout** that reads decoded frames before they are shown, and an optional **human matte** computed in a process of its own.

![One shared depth service, the look-ahead scout and the human matte](https://github.com/5ymph0en1x/SyLC/blob/main/assets/synth3d_pipeline_map.png)

| Stage | Component | Description |
|-------|-----------|-------------|
| **Source** | Decoded video frame | Y/U/V planes already live as GPU textures in SyLC's native renderer — H.264 via edge264; HEVC, VC-1 and MPEG-2 via avcodec. Nothing is copied at full resolution, ever. |
| **Ahead of the picture** | **Look-ahead scout** | A miniature analysis of every decoded frame, run far enough ahead of presentation to see a cut coming. On HEVC one decoded pair is kept prefetched, so the boundary is recorded *before* the first frame of the new shot is shown. |
| **Render Threads** (GPU) | **Pass 1** – Depth-prep shader | YUV → RGB, downscaled to the attached grid — the only pixels that ever leave the GPU, read back through a non-blocking staging ring and explicitly flushed so the copy is readable the same frame. Letterbox bars are cropped out here. An HDR film is read one canonical way, whatever the display is set to. |
| | **Upload** – Geometry texture (RG16) | Two channels come back to the GPU: effective depth and stereo *safety*. Each surface tracks the sequence number and uploads only when a newer version is published. |
| | **Pass 2+3** – Edge-snap upsampling + two-layer DIBR warp | Disparity rebuilt from one coherent 3×3 set of exact depth texels. Thin/diagonal structures take part; snapping gated by real depth spread + image-edge support. **Wherever the depth takes a real step, the near subject and the background behind it are warped as two layers**; elsewhere a fixed-point backward warp with Jacobian visibility fills disocclusions from the background side. |
| | **Stereo Lab** – Final coherence | Reads where each eye took its pixels from. Each reciprocal pair derives one source-space owner and both eyes converge toward it; chroma follows the luma ownership decision over the exact 2×2 footprint of a 4:2:0 sample; isolated specks along contours are repaired. Strictly additive: switched off, the raw pair is untouched. |
| **Shared Depth Service** (CPU) | **Motion** – Scene analysis + optical flow | Luma diff, histogram cut detector, dense pyramid flow estimator. Flow transports temporal state into the new frame; occluded pixels invalidated. Fork-join parallel, bit-exact vs single-thread. Shot boundaries come from three observers: the scout, the source histogram and the depth residual. |
| | **Neural Net** – Depth Anything V3 + confidence | ONNX Runtime, running the model and grid your preset selects. Model's own per-pixel confidence read alongside depth; true depth converted to disparity-like nearness (1/z). |
| | **Spatial Refine** – Clean the observation | Boundary map derived from depth edges confirmed by image edges. Raw inference smoothed *along* surfaces and never across them. Regression guard strict in both directions: error vs ground truth falls ≥8%, shot's left-right volume survives, real surface break comes through undulled. |
| | **Stabilizer** – Layered temporal filter | Confidence-weighted alignment onto running estimate. Per-pixel decisions: calm pixels blend slowly, moving pixels adapt fast, boundary pixels consult 5-frame memory via weighted median. Deadband cuts blend rate of sub-1% model jitter to ~¼; real motion releases it in the same frame. A new shot that correlates *negatively* with the history is treated as the cut it is, never aligned upside down. |
| | **Geometry** – Foreground ownership | Re-reads model's RGB input; at every ambiguous contour, decides which surface the pixel belongs to. Supported near layer may reclaim its eroded border; nothing else may. Four channels out — stabilized depth, foreground-owned depth, stereo safety, repair strength. |
| **Human matte** (own process, optional) | MatAnyone 2 + contour transport | Outlines the people on screen. Bidirectional luma flow carries each matte from its source frame to the frame actually displayed, inside a sparse band around the contour. Absent, late or untrusted, the conversion runs on depth alone. |
| **The Trick** (GPU) | Six texture views, swapped in place | Renderer binds synthesized planes exactly where source's left/right planes would be. Everything downstream untouched: framepack, Dual Projector, Glasses F-SBS output, subtitles, NVENC stream to Quest. On the exact first frame of a new shot the disparity budget is zero; it ramps back in over 300 ms after cuts/seeks. |

---

## Why one number per pixel was not enough

A depth model is trained to be right about surfaces, not about silhouettes. On a shot where an arm reaches toward the camera, Depth Anything keeps the core of that arm and hands its skin border back to the screen plane — so the warp splits a limb down its length.

The fix is **more channels**:

| Channel | Role |
|---------|------|
| **R – Stabilized depth** | The temporal filter’s reference, unchanged. |
| **G – Foreground‑owned depth** | Conservative proposal: a near layer supported by the image may extend into the contour it lost. |
| **B – Stereo safety** | How much parallax this pixel has earned. Unresolved pixels keep a reduced local budget instead of a confident wrong shift. Since 5.5.1 an unsafe area stays with its surroundings rather than being flattened toward the screen plane — which could bring a blurred background forward, in front of the subject. |
| **A – Repair strength** | How much of this pixel is reconstruction rather than measurement — so nothing downstream mistakes one for the other. |

> The repaired arm is *repaired, not trusted*: it comes back to the foreground where it belongs, while its safety channel holds its disparity below that of a fully‑measured surface.

---

## Two layers — where one picture used to be stretched

A converter that warps a single picture has nothing to put behind a subject it has just moved aside. It stretches what is there: a fringe around hair, a doubled edge along a tower, a trail behind anything that flies. Since **5.5.1**, wherever the depth takes a real step — and only there — the renderer draws **two layers**: the subject, and the background continued behind it, each warped on its own.

![One picture stretched, against two layers at a depth step](https://github.com/5ymph0en1x/SyLC/blob/main/assets/synth3d_two_layers.png)

It acts at depth *steps* only: a flat area or a gentle slope is still one picture. The first prototype acted everywhere, and lost two stills out of three in a blind test. A soft edge — defocus, a strand of hair — is a *mix* of its two sides, so the two layers share that mix; the first version un-mixed only the near one, and the far layer drew the contour a second time.

**Measured:** stray thin lines along the contour of a close-up, 2727 and 3688 (left eye, right eye) with one picture, **229 and 254** with two; the contour's frame-to-frame flicker is divided by ten. **Seen:** in a blind test in motion on a projector, preferred on sharp subjects (hair, a tall tower), similar everywhere else, never below. The soft-edge refinement, measurable as it is, could not be told apart by eye — it stays because it is never worse.

---

## A cut is a shape, not a threshold

A depth map is always a frame or two behind the picture it describes, so a cut is the one moment a converter cannot afford to miss: the new shot would be warped with the old shot's geometry. Three independent observers report a boundary — the look-ahead scout, the source histogram and the depth residual — and each release since 5.2.0 closed a different way of missing one.

![A hard cut, a flash and a low-contrast cut, seen by a threshold and by shape](https://github.com/5ymph0en1x/SyLC/blob/main/assets/synth3d_cut_shape.png)

| Failure | What was happening | Answer |
|---------|--------------------|--------|
| **One torn frame at every cut** (5.2.1) | The scout's advisory was refreshed at 10 Hz while frames present at 24: on the first frame of a new shot it still announced a *future* cut. | The advisory is dead-reckoned against its own age. |
| **Low-contrast cuts invisible** (5.3.1) | A flash and a hard cut spike the same measure; a bare threshold stays safe from flashes only by staying high. On one passage, 7 hard cuts out of 16 were missed. | Judge by **shape**: arm on the exceedance, confirm on the return to calm — which a flash never does. |
| **The boundary arrived after its frame** (5.3.1) | Confirming a cut needs the frame after it; by then the first frame was already on screen. | One decoded pair is kept ahead; and whatever the metadata claims, the first frame of a new shot is rendered flat. |
| **History cleared twice** (5.3.1) | Two observers reporting the same cut reset the temporal memory twice. | Clears fell from 44.6 to 26.9 per minute; late boundaries lost: 20 → 1. |
| **Dark films** (5.5.1) | The scout armed on an absolute bar that a dark film never reaches: 16 cuts in one minute, 3 seen. | It also judges by scale, against the film's own ambient level: **13 of 16**, and none of the screen flickers that look like cuts. |
| **A shot stabilized upside down** (5.5.1) | After a cut nobody detected, the stabilizer could align the new shot on the old history with a negative gain — near for far, and quiet about it: −0.82 against the reference. | An inverted correlation is treated as the cut it is: **+0.88**. |

---

## The human matte — an outline the depth model cannot give

Depth knows surfaces; it does not know where a person ends. **MatAnyone 2** does, and since 5.3.0 its matte takes part in forming the picture: it keeps hair and silhouettes on the right side of the contour.

- **A process of its own.** PyTorch runs beside the player, never inside it. Disabled, absent or crashed, the conversion runs on depth alone.
- **Carried to every frame.** Matte inference is slower than the film — about 13 mattes a second at 512p beside a busy depth engine. Bidirectional luma flow carries each matte from its source frame to the frame actually displayed, inside a sparse band around the contour; flat interiors and unrelated background are left bit-exact.
- **Trusted only when it says so.** The transport publishes its own decision: full contour reconstruction needs a confidence of 68 % or more, and nothing survives a hard 520 ms lifetime. Everything resets with a cut or a seek.
- **Off the interface thread** (5.5.0). Preparing the matte cost 19 ms of every 41.7 ms frame; it now costs 0.1 ms there, and a late matte never costs a frame.
- **Installed on demand** (5.5.0). *Human matte* in the 2D→3D menu, right under *Depth models*: 73 pinned files, 3.09 GiB to download, 4.84 GiB on disk, each fetched from its own publisher and checked by SHA-256. It needs an NVIDIA GPU (compute capability 7.0 or later). MatAnyone 2 is its authors' work under the S-Lab License 1.0 (non-commercial use); the player shows that licence before the first byte and redistributes none of it.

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

Two refinements since 5.2.0. On a natively wide master the shape comes from the **coded frame dimensions**, which belong to the file and not to the position — so a seek no longer sends the selection back through the square grid (aspect re-decisions over nine seeks: 9 → 1). And 16:9 content deliberately stays square, where a rectangle would cost real vertical detail instead of black.

---

## Three presets — pick your trade‑off, mid‑movie

The *Depth preset* submenu trades contour fidelity against refresh rate. Switching re‑arms synthesis in a couple of seconds without stopping the film.

| Preset | Model | Grid | Performance |
|--------|-------|------|-------------|
| **Quality** (default) | DA3‑Base | 756 | 6.6 maps/s (DirectML) |
| **Balanced** | DA3‑Base | 518 | 11.9 maps/s (DirectML) |
| **Performance** | DA3‑Small | 518 | 11.8 maps/s (DirectML) |

> **Reading these figures.**  
> The DirectML rates above date from 5.2.0 and have not been re-measured since.  
> With TensorRT on the development machine (RTX 4090), Quality on a Scope grid delivers **24.0 depth maps/s on a 23.976 fps film** — one map per frame, the engine waiting for the film rather than the reverse. On a 59.94 fps source, Quality delivers 42 to 55 maps/s and Performance 59.9.  
> Depth is stabilized in *video time*, not compute time: a slower GPU changes how often the depth refreshes, never how it behaves.

---

## Where the frames went

Real-time conversion is a scheduling problem before it is a machine-learning one: the answer is due every 41.7 ms, forever, while the same GPU decodes video and draws two outputs. Two releases were spent with a stopwatch, and every cause below was measured before it was touched.

![What two jobs took from the interface thread, before and after](https://github.com/5ymph0en1x/SyLC/blob/main/assets/synth3d_frame_budget.png)

| Cause | Measured | After |
|-------|----------|-------|
| **A copy issued but never submitted** (5.2.1) | A 1080p frame carries so little GPU work that the driver never flushed its command buffer: 436 stalled hand-offs in 1991 and 19.5 maps/s — while the *harder* 4K file never missed. | One flush after the copy: **1** stall, 24.0 maps/s. |
| **The matte prepared on the interface thread** (5.5.0) | 19 ms of every 41.7 ms frame. | 0.1 ms, and the mattes are identical bit for bit. |
| **One frame per second, and not ours** (5.5.0) | A vsync-locked 3D output was granted 23.00 pictures a second instead of 23.976: one repeated picture every 1.024 s. | The 3D output presents without waiting for the refresh; the swap chain still queues one frame and cannot tear. Where that 23 comes from, we still do not know. |
| **The luck of the start** (5.5.0) | Presenting held the interface 1 to 35 ms per frame, depending on where in the refresh cycle playback happened to begin: 40 or 71 frames lost per 30 s on an unlucky start. | The wait belongs to a thread with nothing else to do: 0 or 1 lost. |
| **The first seconds** (5.5.0) | 2.6 to 3.1 s frozen on the first converted frame — the display driver compiling a shader in the very frame that needed it. | Shaders exist ahead: under 15 ms. |

---

## A real stereo film as the judge

Until 5.5.1 the conversion was judged by eye and by synthetic scenes. It is now scored against the truth: take a 3D Blu-ray, convert its left eye, and compare the order of depths we produce with the one the film's own right eye holds.

![Agreement with the film: the model alone 0.75, on screen 0.14 before and 0.51 now](https://github.com/5ymph0en1x/SyLC/blob/main/assets/synth3d_stereo_judge.png)

Almost everything was being lost *after* the model, in our own code: the shot stabilized upside down (see the cuts above), and a safety rule that sent every doubtful area — about a third of the picture on that film — to the screen plane, whatever surrounded it. Unsafe areas now stay with their surroundings.

The same method settled the HDR question. The small conversion that prepares the picture for the depth model used to follow the display: the same film got one depth on an SDR monitor and another on an HDR projector. It is now read one way, whatever the screen. Against the SDR master of the same film: error 0.092 and 0.075 for the two old readings, **0.052** for the new one.

The tool is in the repository (`tools_dev/eval_mvc_reference.py`): any 3D Blu-ray you own can judge the conversion. One film and twelve excerpts so far — and the candid part: shown blind, the second fix was not seen by the viewer. The instrument says the scene is in a better order; the eye has not confirmed it yet.

---

## What separates this from a naive converter

| Problem | SyLC's answer |
|---------|----------------|
| **Temporal stability** | Per-frame depth aligned onto running estimate by confidence-weighted fit. Per-pixel blend rate driven by measured motion; depth range adapts slowly. |
| **Surface memory** | Five motion-compensated past observations per pixel. At calm boundaries, weighted *median* picks foreground or background, never between. Real movement erases instantly. |
| **Silhouette fidelity** | Guided upsampler reads luma to decide *which side* a pixel is on, never how deep. Owned contours restore eroded limbs; the optional human matte settles the outline of people. |
| **Disocclusion** | Two layers at depth steps: the background is continued behind the subject instead of stretched beside it. Elsewhere the warp analyzes its own mapping (Jacobian), resolves conflicts nearest-wins, and checks every background donor against samples deeper on the background side — so a piece of a face never fills the gap next to it. |
| **Binocular coherence** | Stereo Lab makes both eyes converge on one source owner per pixel, and never lets chroma recolour a patch in one eye only. |
| **Cut comfort** | Three observers, judged by shape rather than magnitude. The first frame of a new shot is flat, depth snaps instantly, disparity ramps back in over 300 ms. Seeks get the same treatment. |
| **HDR** | The depth of an HDR film is read one canonical way; it no longer depends on the display the player is driving. |
| **Polarity (war story)** | Depth Anything V3 outputs *true depth* (far = large). A dedicated polarity test (near object > sky) ensures pop-*out* not pop-*in*. Map inverted at source. |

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

- **The matte is never required.**  
  No NVIDIA card, no install, a late or untrusted matte — the conversion runs on depth alone, exactly as it did before the matte existed.

- **Every refinement keeps a way back.**  
  The changes of 5.5.0 and 5.5.1, and most before them, each keep an environment variable that restores the previous behaviour exactly — `SYLC_SYNTH3D_CONTOUR_LAYERS=0` for the two layers, `SYLC_STEREO_LAB=0` for Stereo Lab, `SYLC_SYNTH3D_MATTE=0` for the matte — so any of them can be A/B-tested on your own screen.

---

## Getting the depth brain, and making it fast

Models are no longer bundled: they are downloaded on demand from Hugging Face at a pinned revision — reducing the installed player from 5.3 GB to **765 MB**.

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

The **human matte** follows the same rule — fetched when asked for, never bundled (see above). A fresh unpack converts on DirectML, on depth alone, until you choose otherwise.

---

## The menu: two presets, two dials, three inspectors

- **Depth preset** – what the AI computes: which model, on which grid (table above).
- **Stereo geometry** – how it reaches your eyes: *Comfort* (0.8 % parallax, most of the scene behind the screen) or *Cinema* (1.4 %, balanced in front of and behind it).
- **Depth strength** – maximum parallax budget, from 0.5 % to 3 % of the image width.
- **Convergence** – where the screen plane sits; moves the whole scene through the window. **Auto convergence** places it per shot from the scene's own depth statistics.
- **Temporal fill (experimental)** – fills disocclusions with background remembered from earlier frames.
- **Depth view** – false-color nearness map, plus warm mask wherever the warp had to reconstruct disoccluded pixels.
- **Live diagnostics** – one status line: provider, active preset and grid, delivered depth rate, age of the current map, matte cadence, cut count. The log carries the full per-stage breakdown.
- **Projection room calibration…** – the screen width and viewing distance behind Stereo Lab's physical comfort envelope.

---

## What is not done

Stated plainly, as the release notes do:

- The 2D→3D **export** still warps one picture; the two layers are live playback only.
- Depth begins about five seconds after the conversion is switched on (the engine's load), and the matte still arrives late.
- Where three depths meet, a few wrong pixels remain; at high strength some contour lines remain (2 to 8 times fewer, not none).
- Everything on this page was measured on one machine — an RTX 4090 and a Sony 3D projector — and the contour work was judged on one film. DirectML rates have not been re-measured since 5.2.0.

---

## Footer

**SyLC 3D Player v5.5.1** · Depth models: Depth Anything V3 *Base* and *Small* — ten graphs each (756 and 518 squares, plus 1.85 / 2.00 / 2.20 / 2.35 rectangles), all Apache-2.0, downloaded from a pinned Hugging Face revision. Human matte: MatAnyone 2 (S-Lab License 1.0, non-commercial use), installed on demand and never redistributed. Inference by ONNX Runtime (MIT) + DirectML, with an in-app TensorRT opt-in. Synthesis is available on any 2D video decoded by SyLC's native pipeline — 2D Blu-rays included —, feeds every 3D output including Glasses F-SBS, and streams to Meta Quest with zero receiver changes.

> *Because 3D still matters.*
