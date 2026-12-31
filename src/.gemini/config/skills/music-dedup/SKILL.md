---
name: music-dedup
description: >-
  Normalize filenames, remove duplicate recordings, and drop live/acoustic/DVD
  versions when a studio version exists across large untagged music libraries
  (especially USB flash drives). Use when asked to clean, normalize, or
  deduplicate downloaded or USB music collections.
---

# Music Deduplication

Clean, normalize, and deduplicate mixed, untagged audio libraries (`.mp3`, `.m4a`, `.opus`, `.ogg`, `.flac`, `.wav`, `.wma`), including FAT32/exFAT USB drives.

## Policy Defaults

Confirm with the user if unspecified; otherwise follow these defaults:
- **Order of operations**: normalize all filenames first, then remove obvious duplicates and live versions, then verify remaining files by audio.
- **Studio vs live**: treat `Ao Vivo`, `Live`, `Acústico`/`Acoustic`, and live `DVD` releases as live; drop them only when a studio version exists. Studio CDs (e.g., `CD Diamante Bruto`, `CD Vol 1º`) are not live.
- **Covers** (same song, different artist): keep one version, the most well-known recording/artist (even if a live DVD hit beats a lesser-known studio cover).
- **Same recording, different formats**: prefer modern lossy/lossless (`.flac`/`.wav` > `.m4a`/AAC/`.opus` > `.mp3`), then higher bitrate.
- **Medleys / pot-pourris**: never auto-merge with single-track files.

## Workflow

1. **Snapshot & inspect**:
   - Record all original filenames and extensions. Check embedded tags with `ffprobe` (many YouTube downloads lack tags unless `--embed-metadata` was used).
   - Keep a JSON rename/removal log in scratch so changes are auditable.
2. **Normalize filenames first**:
   - Decode HTML entities (`&amp;`), repair UTF-8-as-Latin-1 mojibake (e.g., `SolimÃµes` -> `Solimões`), normalize to `NFC`, strip bidi control characters (`\u200e`, `\u202a`–`\u202e`, `\ufeff`).
   - Replace fullwidth/YouTube punctuation (`＂`, `⧸`, `｜`, `：`, `？`, `＊`, `♫`, `♪`), URL-encoded `+` spaces (only when `+` acts as word separator, not song medley joiner ` + `), `(copy)`, `.wmv`, promo/video tags (`Vídeo Oficial`, `Official HD/Music Video`, `Áudio Oficial`, `Clipe Oficial`, `Pseudo Video`, `HD`, `4k`, `Album Version`, `2005 Remaster`), `#hashtags`, `@handles`, and leading single-digit track prefixes (without stripping numeric titles like `24`, `60`, `1000`, `120...`).
   - Preserve `(Ao Vivo)`, `(Acústico)`, and `(DVD ...)` markers during normalization so step 3 remains transparent.
   - On FAT32/exFAT, perform case-only renames via a two-step temporary filename and never overwrite colliding targets (suffix `(2)` until step 3).
3. **Group & remove obvious duplicates/live versions**:
   - Avoid these regex traps:
     - Do not treat Portuguese `com` as a guest-artist separator (breaks `Assino Com X`).
     - Strip `ft.`/`feat.`/`part.` only up to the next `-`, `(`, or `)` (not to end-of-line, since titles often follow).
     - Do not strip leading `É` as conjunction `e` (breaks `É o Amor`, `É Minha Vida`).
     - Guard against title-equals-album collisions after stripping DVD names (e.g., `MENOS É MAIS - DVD Menos é Mais`).
   - Run `ffprobe` only on candidate groups (`size > 1`) for duration, codec, and bitrate.
   - Also run fuzzy (`difflib.SequenceMatcher >= 0.82`) and word-subset containment checks to catch singular/plural variants, glued tags (`entregaAO VIVO`), typos, and extra subtitles.
   - Review ambiguous groups manually before deleting.
4. **Verify audio for hidden duplicates & held-out pairs**:
   - If `fpcalc` (Chromaprint) is unavailable, use `ffmpeg` **3-band derivative RMS cross-correlation** (`lowpass=f=250`, `bandpass=f=600:width_type=h:w=700`, `highpass=f=1200`, 100ms buckets, taking the minimum Pearson `r` across all three bands). Do **not** rely on a 1-band RMS loudness envelope alone, as unrelated songs with similar dynamics produce false positives.
   - Typical separation: same recording scores `min r >= 0.45–0.97` near `shift = 0`; unrelated songs drop to `~0.04–0.17`.
   - Cache extracted features in scratch JSON so matching iterations do not re-read the USB drive.
5. **Resolve remaining ambiguous / generic / homonymous files**:
   - Waveform matching cannot detect different recordings of the same song or separate distinct songs sharing a title.
   - Inspect a 20–30s clip (`read_file` with `AudioOptions: {StartTime: 35000, EndTime: 55000}`), check source YouTube IDs via `yt-dlp` if download logs exist, and search distinctive lyrics to confirm exact title and artist before deleting or renaming.
6. **Verify & safely eject USB drives**:
   - Confirm final counts by extension and free space, run `sync`, then unmount and power off (`udisksctl unmount -b <dev> && udisksctl power-off -b <dev>`).
   - Never rely on `trash-put` on FAT32/exFAT drives; either confirm deletions explicitly or quarantine outside the USB root so media players do not scan discarded folders.
