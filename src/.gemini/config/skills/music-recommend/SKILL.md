---
name: music-recommend
description: Analyze the user's music library in ~/Music and recommend new works, artists, or recordings aligned with their taste. Use when the user asks for music recommendations, library analysis, or what to listen to next, regardless of the current working directory.
---

# Music Recommend

Recommend new music based on the user's existing collection in `~/Music`.

## Workflow

1. **Scan the library** (regardless of CWD):
   ```bash
   find ~/Music -type f -not -path '*/.*' | sort
   ```
2. **Analyze taste and gaps**:
   - Group existing tracks by genre/folder (`Concert/`, `Catholic/`, `General/<Language>/`).
   - Identify core composers, performers, eras, moods, and languages already present.
   - Spot natural bridges or missing companion works (e.g., missing concertos, cycles, or related artists).
3. **Present recommendations**:
   - Keep formatting clean: outer category/artist titles outside bullet lists, bullets only for the innermost items.
   - Write concert/classical work titles in English; write other genres in their original language and script.
   - Include a brief description of each recommended work or artist and why it fits the collection.
