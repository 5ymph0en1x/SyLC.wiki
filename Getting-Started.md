# Getting started

> **From ZIP file to first stereoscopic frame.**  
> No installer, no codec pack, no ritual sacrifice to a filter graph.

SyLC is distributed as a portable Windows x64 folder. Everything required for ordinary playback lives beside the executable: Python runtime, native decoder, demuxers, audio engine and rendering dependencies. The large AI depth models are deliberately separate and only needed for optional 2D→3D conversion.

---

## Before you begin

| Requirement | Why it matters |
|---|---|
| **Windows 10 or 11, x64** | The released native module and D3D11 renderer target 64-bit Windows |
| **AVX2-capable CPU** | The shipped native module requires AVX2; `edge264` then selects the best compatible SIMD path at runtime |
| **Direct3D 11-capable GPU** | Every current video path ends in the native D3D11 renderer |
| **HDR-capable display, optional** | Required only if you want HDR output to remain HDR on the panel |
| **Enough disk space** | The player is portable; optional depth packs add roughly 960 MB for Small and 3.67 GB for Base |

If your machine dates from roughly the last decade, the CPU requirement is usually uneventful. “Usually” is not a diagnostic, however; very old or deliberately low-feature virtual CPUs deserve a quick AVX2 check.

---

## Install the portable build

1. Open the [SyLC releases page](https://github.com/5ymph0en1x/SyLC/releases).
2. Download the current **Windows x64 portable folder** asset.
3. Extract the entire archive to a normal writable folder.
4. Run `SyLC_3D_Player.exe` from inside that folder.

Do not pull the executable out by itself. Its DLLs and support files are not decorative entourage; they are the application.

> **First-run principle:** start with a normal local video file. It proves that the renderer and audio path work before an optical drive, ISO mount, projector handshake or neural network joins the conversation.

---

## Open your content

| What you have | Best way to open it | What happens next |
|---|---|---|
| `.mkv`, `.mp4`, `.mov`, `.avi`, `.webm`, raw `.h264` | **Open file** or drag-and-drop | SyLC probes codec and stereo layout, then selects the native route when available |
| Raw `.ssif` or `.m2ts` | **Open file** or drag-and-drop | The Blu-ray stream is opened directly; no remux is required |
| Blu-ray disc or BDMV folder | The **disc** button or drag-and-drop | Playlists are ranked by real duration and the 3D feature is preferred |
| Blu-ray `.iso` | **Open file** or drag-and-drop | Windows mounts it without elevation; SyLC scans the mounted BDMV tree and releases it on exit |

When stereoscopic content is recognized, the format badge names what SyLC found. That badge is more trustworthy than a filename containing `3D_FINAL_REAL_v7`, which is admittedly a low bar.

---

## Pick the presentation, not the codec

The source format and the display format are separate decisions. An MVC disc does not force one physical output arrangement; it supplies two synchronized eyes, which SyLC can present in several ways.

| Presentation | Use it for |
|---|---|
| **MultiView** | The normal two-eye path; opens the detached frame-packed output where appropriate |
| **Side-by-Side** | Displays that expect left and right eyes horizontally packed |
| **Top-Bottom** | Displays that expect vertically packed eyes |
| **Dual Projector** | Two independent output windows, one per eye |
| **Glasses** | Full-SBS signal for the glasses/output workflow |

Move the detached window to the target display, then use the display's normal 3D mode. The embedded view remains useful for controls and synchronization; it is not a third eye, despite appearances.

If depth looks inverted, change the **eye order**. Incorrect eye order turns foreground into background and can make a perfectly good shot feel like architecture designed by M. C. Escher.

---

## Optional: enable live 2D→3D

You can skip this entire section when playing authored 3D. MVC, MV-HEVC and packed stereo do not need a depth model.

1. Open the **2D→3D** menu.
2. Choose **Depth models…**.
3. Install **Small** first. It is the lighter pack and enables all three presets.
4. Add **Base** if you want the higher-quality model used by Quality and Balanced.
5. Enable 2D→3D on an ordinary 2D source.

Downloads are resumable and every model file is checked against its SHA-256 manifest. DirectML is the default backend and needs no NVIDIA-specific setup. TensorRT is an optional acceleration path, not an admission ticket.

The three depth presets control computation, not artistic intensity:

| Preset | Model strategy | Best first use |
|---|---|---|
| **Quality** | Base model, larger grid | Maximum contour detail when refresh rate is sufficient |
| **Balanced** | Base model, smaller grid | Same model family with a lighter spatial workload |
| **Performance** | Small model, smaller grid | Lower-power GPUs or the chase for source-cadence updates |

**Depth Strength** and **Convergence** are the artistic controls. Start gently. Human vision is very good at spotting implausible stereo and very bad at filing a polite complaint afterward.

For the full mechanism, see [[Real-time 2D→3D AI pipeline|Real‐Time-2D-→-3D-AI-Pipeline]].

---

## Everyday controls

| Key | Action |
|---|---|
| `Space` | Play / pause |
| `Esc` | Leave fullscreen |
| `]` | Delay video by 50 ms relative to audio |
| `[` | Advance video by 50 ms relative to audio |

The A/V trim is remembered. Use it to compensate for the latency of your actual audio chain, especially an AVR, Bluetooth device or projector that adds processing behind SyLC's back.

While the **range bar** is open (export menu → *Export a range…*), `I` / `O` set IN / OUT on the picture shown, `←` / `→` move the last mark (`Shift`: a second), `Enter` exports and `Esc` closes the bar. See [[SyLC Cast and MV-HEVC export|SyLC-Cast-and-MV-HEVC-Export]].

Hover the timeline to preview the landing frame. On supported sources the preview is decoded in-process by the same family of engine used for playback, and clicking lands on the frame you were shown — a small courtesy that seek bars have somehow spent decades treating as optional.

---

## A healthy first session looks like this

- The file opens and audio begins without an external codec prompt.
- A detected 3D source shows a stable format badge.
- Both eyes remain paired during play, pause and seek.
- The detached output keeps the intended aspect ratio.
- HDR content looks correct when Windows HDR and the target display are both enabled.
- Optional 2D→3D reports an active provider, model/grid and depth refresh rate.

If one of those does not hold, go to [[Troubleshooting and diagnostics|Troubleshooting-and-Diagnostics]]. If you are unsure what kind of source you have, start with [[Media formats and 3D modes|Media-Formats-and-3D-Modes]].
