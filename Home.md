# SyLC 3D Player

> **A modern home for the 3D format the industry left behind.**  
> MVC Blu-rays, packed stereo, MV-HEVC and ordinary 2D video — decoded honestly, rendered natively, and never asked to pretend that one eye is two.

<p align="center">
  <img src="https://raw.githubusercontent.com/5ymph0en1x/SyLC/main/GUI.jpg" alt="SyLC 3D Player interface" width="920" />
</p>

SyLC is a free, open-source stereoscopic player for Windows. It reconstructs both views of H.264/MVC content with its own decoder, handles modern HEVC and MV-HEVC sources, preserves HDR through a native Direct3D 11 renderer, and can even synthesize stereo depth from an ordinary 2D film in real time.

That is the short version. The longer version contains decoded-picture buffers, optical flow, scRGB swapchains and at least one bug caused by a Windows macro. In other words: welcome to the wiki.

---

## Choose your way in

| You want to… | Start here |
|---|---|
| Watch a film without first earning a degree in video compression | **[[Getting started|Getting-Started]]** |
| Know whether a file is MVC, SBS, MV-HEVC or merely wearing a suspicious trench coat | **[[Media formats and 3D modes|Media-Formats-and-3D-Modes]]** |
| Open a disc, BDMV folder or ISO — or rescue one before the optical drive develops opinions | **[[Blu-ray, ISO and disc archiving|Blu-ray-ISO-and-Disc-Archiving]]** |
| Turn a flat film into live stereoscopic 3D | **[[Real-time 2D→3D AI pipeline|Real‐Time-2D-→-3D-AI-Pipeline]]** |
| Understand how HDR reaches the display without an SDR detour | **[[HDR and native rendering|HDR-and-Native-Rendering]]** |
| Follow a compressed frame from container bytes to two synchronized eyes | **[[Architecture: from bits to two eyes|Architecture-From-Bits-to-Two-Eyes]]** |
| Stream to a Quest or export an Apple-compatible spatial `.mov` | **[[SyLC Cast and MV-HEVC export|SyLC-Cast-and-MV-HEVC-Export]]** |
| Compile the decoder, native module and portable application | **[[Building from source|Building-from-Source]]** |
| Diagnose a stubborn source or collect a useful bug report | **[[Troubleshooting and diagnostics|Troubleshooting-and-Diagnostics]]** |
| See what “correct” means when pixels, timing and regressions are involved | **[[Engineering standards and validation|Engineering-Standards-and-Validation]]** |

---

## One player, several kinds of 3D

“3D video” is not one format. It is an extended family that only agrees on the number of eyes.

| Source | What is stored | What SyLC does |
|---|---|---|
| **H.264 MVC** | A full base view plus a dependent view predicted from it | Demuxes and decodes both views in lockstep with the extended `edge264` pipeline |
| **MV-HEVC** | Two HEVC views in one multiview bitstream | Requests both signalled views, pairs them by timestamp and sends them to the same stereo renderer |
| **SBS / TAB** | Both eyes packed into one ordinary frame | Detects the layout, splits the frame and preserves each eye's intended aspect |
| **2D video** | One perfectly respectable eye | Plays it as 2D, or feeds the optional real-time depth pipeline when you ask for synthesis |
| **Blu-ray / BDMV / ISO** | Playlists, clips, metadata and sometimes interleaved MVC streams | Finds the main feature, prefers its real 3D path and falls back honestly when only 2D is available |

All of those paths eventually meet the same native renderer. This matters more than it sounds: subtitles, frame-packed output, Dual Projector, Glasses output and SyLC Cast should all see the same frame pair — not five slightly different interpretations of it.

---

## The design rule behind the machinery

SyLC follows a simple hierarchy:

1. **Keep playback alive.** Optional features may fail; the film should not.
2. **Keep the eyes together.** A plausible frame pair with mismatched timing is not valid stereo.
3. **Preserve the signal.** HDR, colour metadata, aspect ratio and authored subtitle depth are part of the picture.
4. **Measure before optimizing.** “The GPU looks busy” is not a timing model.
5. **Make the fallback visible.** Silent 2D is how this whole problem started.

The result is technical software with a user-facing conscience: fast paths are native, fallbacks are deliberate, diagnostics describe the actual pipeline, and correctness gates are treated as features rather than paperwork.

---

## Documentation map

### Watch

- [[Getting started|Getting-Started]]
- [[Media formats and 3D modes|Media-Formats-and-3D-Modes]]
- [[Blu-ray, ISO and disc archiving|Blu-ray-ISO-and-Disc-Archiving]]
- [[Troubleshooting and diagnostics|Troubleshooting-and-Diagnostics]]

### Understand

- [[Architecture: from bits to two eyes|Architecture-From-Bits-to-Two-Eyes]]
- [[HDR and native rendering|HDR-and-Native-Rendering]]
- [[Real-time 2D→3D AI pipeline|Real‐Time-2D-→-3D-AI-Pipeline]]
- [[SyLC Cast and MV-HEVC export|SyLC-Cast-and-MV-HEVC-Export]]

### Build and verify

- [[Building from source|Building-from-Source]]
- [[Engineering standards and validation|Engineering-Standards-and-Validation]]
- [Source repository](https://github.com/5ymph0en1x/SyLC)
- [Releases](https://github.com/5ymph0en1x/SyLC/releases)

> **Version note:** the wiki explains architecture as well as released behaviour. When a detail is package-specific, the release page and its notes remain the authority. Code moves quickly; photons remain distressingly punctual.

---

<p align="center"><em>Because 3D still matters.</em></p>

