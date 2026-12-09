# HDR and native rendering

> **HDR is not a brightness checkbox.**  
> It is a chain of numerical promises, and breaking any one of them produces a very expensive shade of grey.

SyLC's current renderer is a native C++ Direct3D 11 engine. Decoded YUV planes move directly into D3D11 textures; a shader performs colour conversion and stereo assembly; the final surface is presented through DXGI. The retired Qt/RHI path is not waiting backstage with a fake moustache — there is one production renderer.

---

## The signal path

```text
compressed video
      │
      ▼
decoded Y / U / V planes ──► D3D11 textures
      │
      ▼
stream-aware shader
  • range expansion
  • YUV matrix
  • transfer-function handling
  • gamut conversion
  • stereo packing / scaling
      │
      ▼
RGBA16F scRGB swapchain ──► DXGI ──► Windows HDR desktop ──► display
```

The important absence is an 8-bit SDR intermediate. Once PQ highlights have been decoded into the renderer's linear-light space, they remain high precision until presentation.

---

## Reading the stream, not guessing from the resolution

Resolution does not identify HDR. A 4K stream can be SDR; a lower-resolution stream can carry HDR metadata. SyLC selects conversion from the decoded stream's actual properties:

| Signal property | Typical value | Renderer consequence |
|---|---|---|
| Transfer | SMPTE ST 2084 / PQ | Convert code values through the PQ EOTF to absolute luminance |
| Transfer | ARIB STD-B67 / HLG | Decode with the BT.2100 reference (a 1000 cd/m² display), then the same HDR path as PQ |
| Primaries | BT.2020 | Convert wide-gamut linear RGB into the scRGB output basis |
| Matrix | BT.2020 non-constant luminance | Use the matching YUV→RGB transform |
| Bit depth | 10-bit, often P010 | Upload through the 16-bit plane path with the correct scale |
| SDR metadata | BT.709 and conventional transfer | Use the SDR branch without pretending it is PQ |
| Range and matrix of SDR | Video range; untagged HD | Expand the video range for the stream's bit depth; an untagged HD stream is BT.709, an untagged SD one BT.601 |

Dolby Vision profiles with an HDR10-compatible base layer can play through that base layer. Dynamic RPU metadata is not applied; the fallback is explicit HDR10 compatibility, not full Dolby Vision rendering.

---

## Why scRGB?

Windows HDR composition expects a linear, floating-point representation for mixed desktop content. SyLC uses an **RGBA16F scRGB** swapchain when HDR output is active.

scRGB provides:

- enough precision for smooth gradients and HDR highlights;
- linear-light values suitable for predictable composition;
- headroom above conventional SDR white;
- one output representation for the final stereo shader pass.

PQ itself is not stored in the swapchain as “still-PQ pixels.” The shader decodes PQ to linear absolute-light values, maps colour into the output basis, and writes scRGB. That distinction is why copying PQ code values into a float texture would be technically high precision and visually nonsense.

---

## Which windows get HDR, and how bright

The HDR path is taken by **an HDR film on a display in HDR**, and by nothing
else. An SDR film keeps the SDR path on every display. SyLC asks Windows for
the HDR state of the screen each window is on (its "advanced colour" state): a
screen in Windows 11's automatic colour management, wide colour on an SDR
panel, is not taken for HDR. A window that moves to another display, or a Dual
Projector window opened mid-film, takes its own display's path. Since 5.5.2 the
frame-packed 3D window says which one in its title: **"3D Frame-Packed Output
— HDR"** or **"— SDR"**.

> Before 5.5.2 the player misread Windows' answer and took every display for
> SDR: HDR films were always converted.

On an HDR display, the film is fitted to the panel. Windows tells the player
the display's peak, and the film's highlights above it are folded in with the
ITU-R BT.2390 curve instead of being cut by the panel. How bright the film is
shown is a choice, in **Picture format → HDR brightness**:

| Level | What it does |
|---|---|
| *As mastered* | The film's own absolute light — right for a dark room |
| *Brighter* | Halfway to the desktop's brightness |
| *Like the desktop* (default) | The film at the scale Windows uses for every SDR picture, the brightness you set for the desktop; never below the mastering |

Subtitles follow the same brightness and folding, so they sit at the film's
white; the playback controls stay at Windows' SDR brightness.

On an SDR display, an HDR film is converted to SDR with the same BT.2390 curve
(to a 100 cd/m² white, then the BT.1886 display encoding), which comes close
to a studio's own SDR grade. The SDR export of an HDR film uses that very
function, drawn off screen (see [[SyLC Cast and MV-HEVC export|SyLC-Cast-and-MV-HEVC-Export]]).

| Environment | Intended result |
|---|---|
| HDR film, Windows HDR on for that display | HDR path, fitted to the display, at the chosen HDR brightness |
| HDR film, SDR display or HDR off | BT.2390 conversion to SDR |
| SDR film, any display | SDR path, colours decoded as tagged |

If both paths look identical on genuinely HDR material, something upstream or downstream is probably flattening the signal. If the HDR path looks uniformly grey, suspect a transfer-function mismatch before blaming the film's colourist.

---

## Stereo assembly happens in the same engine

The renderer does more than colour conversion. It also owns the final geometry of the two views:

- MVC and MV-HEVC arrive as separate decoded eye planes.
- SBS/TAB sources are split into per-eye regions.
- Full-SBS eyes are fitted without stretching.
- MultiView output is assembled for the detached stereo surface.
- Dual Projector routes one eye to each window.
- PGS subtitles are composited with their stereo depth.
- 2D→3D can bind synthesized eyes where authored views normally appear.

Keeping those operations together avoids a procession of full-frame copies between UI, CPU and GPU APIs. The picture travels as planes and textures, not as a series of screenshots of itself.

---

## Frame packing and aspect ratio

Frame-packed displays often expect a fixed output geometry while sources arrive in several aspect ratios. SyLC treats each eye's intended picture area as authoritative:

1. derive the eye aspect from source geometry and stereo layout;
2. fit that eye inside its output slot;
3. add letterboxing where required;
4. never stretch one axis merely to occupy every pixel;
5. apply the same geometry to both eyes.

Stretching both eyes equally does not preserve stereo correctness; it preserves stereo wrongness with admirable consistency.

---

## Timing, presentation and the audio clock

Colour-perfect frames are not useful if they arrive late or in the wrong order. Audio runs through libmpv and provides the master timeline. Native video sources expose real presentation timestamps; the presenter compares those timestamps to the audio clock and uses bounded buffering to absorb decode spikes.

The renderer therefore receives a selected eye pair, not “whatever two frames finished most recently.” Back-pressure limits queued work, and expensive key frames do not force the UI thread to stop presenting already decoded frames.

For the full thread and buffer model, see [[Architecture: from bits to two eyes|Architecture-From-Bits-to-Two-Eyes]].

---

## HDR troubleshooting

### The image is washed out

- Confirm Windows HDR is enabled for the display hosting the output window.
- Confirm the display itself entered its HDR mode.
- Test a file with known PQ/BT.2020 metadata.
- Make sure no capture, remote-desktop or mirroring layer has converted the desktop to SDR.
- Look at the 3D window's title: it ends with "— HDR" only when the HDR path is really in use.
- `SYLC_NATIVE_HDR=0` forces the SDR path, for diagnosis only.

### The HDR picture looks too dark

- Check **Picture format → HDR brightness**: *As mastered* is the film's absolute light, dim next to a bright desktop; *Like the desktop* matches it.
- Do not judge by a screenshot. Windows' own capture tools (Win+Shift+S and the like) convert an HDR screen to SDR with a white of 80 cd/m², so the capture looks much brighter than the panel. The Xbox Game Bar keeps an HDR capture.
- `SYLC_HDR_DISPLAY_ADAPT=0` shows the film's absolute light again, without fitting it to the display.

### The image clips or looks over-bright

- Check the display's HDR calibration and desktop SDR-white setting.
- Try **HDR brightness → As mastered**: *Like the desktop* follows the desktop's brightness, which may be set high.
- Disable display-side “dynamic contrast” experiments while diagnosing.
- Verify that the source is not tagged PQ while containing SDR values.

### Only one output is wrong

That usually points to display routing or swapchain state, not stream decoding. Move the same output window between displays and compare. Two windows can share source frames while presenting through different adapters, colour capabilities or Windows HDR states.

---

## A useful correctness test

Use one short clip containing:

- a dark gradient;
- saturated BT.2020 colour;
- a small bright highlight;
- neutral skin tones;
- fine stereo edges near the frame boundary.

Check it in SDR and HDR modes, paused and moving, on both eyes. A spectacular demo reel can hide errors behind spectacle; a dull grey ramp is an exceptionally vindictive witness.
