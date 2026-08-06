# Blu-ray, ISO and disc archiving

> **Open the disc you own. Preserve it before the drive decides otherwise.**  
> SyLC treats Blu-ray structure as information, not as a folder full of very large lottery tickets.

A Blu-ray is more than its biggest `.m2ts` file. The BDMV tree contains playlists, clip timing, stream language metadata, seamless-branch information and — for 3D titles — the relationship between base and dependent views. SyLC reads that structure so it can select the feature by authored duration and feed the correct stereo path.

---

## Four ways to open the same film

| Source | How to open it | Notes |
|---|---|---|
| Physical Blu-ray drive | **Disc** button, drive root, or drag-and-drop | Plays directly from the optical volume |
| BDMV folder | **Disc** button or drag-and-drop the folder | The folder may be `BDMV` itself or its parent |
| Blu-ray ISO | **Open file** or drag-and-drop | Mounted through Windows without administrator rights, scanned, then released on exit |
| Raw clip | Open `.ssif` or `.m2ts` as a file | Useful for direct tests; bypasses title selection |

No remux is required for a normal disc, folder or image. An ISO is streamed from its mounted UDF volume; it is not extracted to another 40–50 GB temporary copy merely to prove that storage is finite.

---

## How SyLC finds the main feature

Naively selecting the largest clip works until it meets seamless branching, obfuscated playlists or a disc full of similarly sized segments. SyLC uses the authored timeline instead:

1. Resolve the BDMV root from the drive, folder or selected path.
2. Parse each `.mpls` playlist.
3. Sum its PlayItem `OUT − IN` durations on the Blu-ray 45 kHz clock.
4. Reject known decoy shapes and rank usable playlists by real running time.
5. Prefer a 3D playlist whose clips resolve to `STREAM/SSIF`.
6. Fall back to the longest valid 2D `.m2ts` feature when no usable 3D stream exists.
7. Only if playlist resolution fails, use the largest viable SSIF or M2TS as a last resort.

The difference is subtle but important: file size asks “which clip is large?”; playlist duration asks “which authored presentation is the film?” The disc usually bothered to answer the second question, so it seems polite to listen.

---

## What SSIF actually contains

Blu-ray 3D stores H.264 MVC views in an interleaved `.ssif` stream. The base view is independently decodable H.264. The dependent view reuses information from the base view and cannot be reconstructed by an ordinary single-view decoder.

SyLC's native demuxer extracts both access-unit families, and the extended `edge264` decoder reconstructs them in one coordinated session. Audio is handled separately and acts as the master clock; completed eye pairs are presented against that clock.

This is why opening an SSIF in a general-purpose player often produces convincing 2D with no warning. Nothing is visibly “broken”; half the encoded work has simply been left at the station.

---

## Seamless branching and split-view backups

Some films are assembled from several clips. SyLC follows the playlist sequence and its timestamps rather than assuming that one physical file equals one uninterrupted feature.

Some BDMV backups retain the 3D authoring metadata but omit physical `.ssif` interleaves. Instead, the base and dependent views survive as separate `.m2ts` files. When the playlist extension data provides a valid pairing, SyLC opens both sources in timestamp-governed lockstep and feeds the ordinary MVC pipeline.

If a pair cannot be established safely, SyLC falls back to the base view in 2D. “We found one eye” is a valid fallback; “the other one was probably around here somewhere” is not.

---

## ISO mounting lifecycle

Opening an ISO follows a deliberately boring lifecycle — the highest compliment one can pay storage code:

1. Reuse the mount if Windows already attached the image.
2. Otherwise request a normal user-level mount.
3. Wait until the UDF volume and `BDMV/PLAYLIST` inventory are actually visible.
4. Scan the feature only after the volume is stable.
5. Track mounts created by the player.
6. Dismount those images during normal shutdown.

The readiness wait matters. Windows can publish a new drive letter before the large UDF inventory is fully browsable; scanning that half-born volume can select a tiny bonus clip or declare a perfectly good image empty.

---

## Archive a physical disc to ISO

The **Backup / Export** menu exposes **Archive Blu-ray to ISO** while a physical disc is available.

The archiver copies the optical volume sector by sector into an ISO image. It does not reconstruct files or reinterpret the filesystem: the output is the byte sequence Windows presents for the volume.

Available safeguards include:

- a destination chosen before reading begins;
- optional **SHA-256** computation for later identity checks;
- an explicit **skip unreadable sectors** mode that fills failed sectors with zeros and reports the count;
- a playback lock while archiving, preventing two readers from making one optical head seek itself into existential despair;
- cancellation and a final success/failure report.

### Strict copy or resilient salvage?

| Mode | Use when | Meaning of the result |
|---|---|---|
| Stop on unreadable sector | The disc should be clean and archival fidelity is mandatory | Any unreadable sector fails the job; a successful ISO is complete |
| Skip and zero-fill | The disc is damaged and retrieving the rest matters | The ISO is structurally sized but not byte-identical; the final count records known loss |

Do not call a zero-filled salvage “verified” merely because it has a SHA-256. A checksum proves that the resulting file stays the same; it does not travel back in time and repair the sector.

---

## Why an ISO can play better than the disc it came from

Optical playback is a real-time workload on a slow mechanical device. MVC adds interleaved views, seeking may require recovery from an earlier access point, audio lives elsewhere in the stream, and a second reader can force the head to shuttle between distant regions.

An ISO moves those reads to normal storage. If a disc is still readable enough to image cleanly, the resulting file removes optical retries, spin changes and head contention from every future viewing. Repeatable corruption that vanishes when the same title is played from ISO is strong evidence against the optical path, not proof that the decoder woke up in a better mood.

---

## Subtitles, languages and seeking

Raw M2TS/SSIF streams often do not carry friendly language labels in the same place as a desktop container. SyLC reads matching CLPI metadata to label audio and PGS subtitle tracks.

During playback:

- PGS display segments are parsed and streamed rather than pre-rendered as a film-long overlay;
- subtitles are drawn on every active display surface;
- authored PG depth is latched so a newly opened eye window starts on the current stereo plane;
- seek state is reset so a subtitle from the previous position cannot haunt the next scene.

Physical-disc seeks are intentionally conservative. The video decoder may need to scan forward from a recovery point while audio remains paused, avoiding simultaneous reads that turn a short seek into a long tour of the platter.

---

## Practical preservation checklist

1. Clean the disc and use a known-good drive.
2. Close other software that may probe the optical volume.
3. Archive with SHA-256 enabled.
4. Keep the reported checksum alongside the ISO.
5. Open the finished ISO in SyLC and test several chapters, seeks and both eyes.
6. Store at least one additional copy on different physical media.

An ISO is a preservation object, not a backup strategy by itself. One perfect file on one failing disk is merely a more modern form of suspense.

For the decode path after the disc is resolved, see [[Architecture: from bits to two eyes|Architecture-From-Bits-to-Two-Eyes]].
