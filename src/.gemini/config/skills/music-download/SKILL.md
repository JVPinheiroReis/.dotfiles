---
name: music-download
description: Download YouTube tracks or playlists with ycm, identify works and performers, rename them to match the ~/Music naming convention, and organize them into the right ~/Music subfolder regardless of the current working directory.
---

# Music Download

Download, rename, and organize music from YouTube links or playlists into `~/Music`.

## Workflow

1. **Inspect links / playlists**:
   - Use `yt-dlp --flat-playlist --print "%(playlist_index)02d | %(id)s | %(title)s | %(uploader)s"` for playlists, or `yt-dlp --skip-download --print "%(id)s | %(title)s | %(uploader)s | %(artist)s"` for individual URLs.
   - Deduplicate identical video IDs.
2. **Download audio with `ycm`**:
   - Run downloads in a temporary/scratch directory (never directly inside `~/Music`).
   - Invoke `ycm` (or `ycpm` for playlists) via an interactive bash subshell passing the URL as `$1` after `--` with stdin closed (`bash -ic 'ycm -- "$1"' _ "$url" </dev/null`), since they are aliases in `~/.bashrc` (`yt-dlp --embed-metadata -o "%(title)s.%(ext)s" -f "ba/b" -x --audio-format m4a --cookies-from-browser chrome+gnomekeyring`). This prevents shell splitting on `?`/`&` and prevents `bash -ic` from consuming lines in loops.
   - For a `.txt` list of links, use `ycm-batch <links.txt>` (`~/.local/bin/ycm-batch`).
   - **Hyprland / Chrome cookie note**: because `XDG_CURRENT_DESKTOP=Hyprland` is unrecognized by `yt-dlp`, it defaults to `BASICTEXT` and fails with `cannot decrypt v11 cookies: no key found` unless `+gnomekeyring` is passed explicitly and `secretstorage` is installed in the `python3` resolved by `#!/usr/bin/env python3` (on this machine, `mise` Python shadows `/usr/bin/python3`; switching/upgrading `mise` Python requires reinstalling `secretstorage`).
   - Use `xargs -P 4` for parallel downloads when handling multiple links.
3. **Rename and organize into `~/Music`** (always using absolute paths under `~/Music`):
   - **Concert music (`~/Music/Concert/<Composer>/<Category>/`)**:
     - Format: `<Composer> - <Original Work Title> <Op./Catalog> - <Performers/Orchestra>.m4a`
     - Write the full work title (form, name, subtitle, and key) in its authentic original language rather than English (e.g., German `Sinfonie Nr. 04 in e-Moll`, `Vier ernste Gesange`; French `Ballade No. 01 en sol mineur`; Italian `Concerto No. 01 in re maggiore`; Czech `Symfonie c. 09 e moll Z noveho sveta`; Russian `Симфония № 06 си минор Op. 74 Патетическая`). Look up the original published title when unsure.
     - Do **not** use Latin accents or diacritics (`a, o, u, ss, c, e, i, s, y, z` instead of `ä, ö, ü, ß, č, é, í, š, ý, ž, ç, à`, etc.) to avoid compatibility issues. Non-Latin scripts such as Cyrillic are allowed and should be kept in their native script.
     - Pad numbers with two digits (`01`, `02`).
     - Place multi-work cycles directly in their own subfolder under the category using the cycle's original title without Latin accents (e.g., `Orchestral Works/Slovanske tance Op. 46/`).
   - **General (`~/Music/General/<Language>/`)**:
     - Use artist subfolders when multiple tracks exist (e.g., `General/English/Roy Orbison/Roy Orbison - Crying.m4a`), or language/theme subfolders with original-language titles.
   - **Catholic (`~/Music/Catholic/`)**:
     - Format: `<Author> - <Title>.m4a`.
4. **Verify**:
   - Confirm no `.m4a` files remain in the scratch directory and list the final destination paths.
