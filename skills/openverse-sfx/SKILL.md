---
name: openverse-sfx
description: Find free sound effects, ambience, and music for video work via the Openverse API (no API key), using the local stdlib helper. Use when a video needs SFX/ambience/music we don't have (train sounds, crowds, nature, UI sounds), and always report the license of anything downloaded.
---

# Openverse SFX — free sounds for video work

Openverse (https://openverse.org, API at api.openverse.org) aggregates openly
licensed media, much of it from Freesound. Anonymous search needs **no API
key** (rate-limited, fine for occasional lookups). This is the route for the
kind of sounds we previously had to fake by hand, e.g. the train whistle,
track rumble, and night ambience the POV series needed.

## Helper

`~/workspace/tools/openverse/openverse.py` (Python stdlib only)

```bash
# search, prints title / creator / license / duration / file URL
python3 ~/workspace/tools/openverse/openverse.py "train whistle" --limit 10

# only commercially-usable licenses
python3 ~/workspace/tools/openverse/openverse.py "rain ambience" --license-type commercial

# download result #2 into a folder
python3 ~/workspace/tools/openverse/openverse.py "train whistle" --download <outdir> --index 2
```

## License rules (do not skip)

- Every result carries its own license. **Always state the license and
  creator of any file you download or hand over.**
- Prefer **CC0 / public domain** for anything going into a published channel
  upload — zero obligations.
- **CC BY** is fine with attribution (credit the creator in the description).
- **CC BY-NC** is NOT safe for monetized/commercial channel use — avoid for
  uploads unless Rangga explicitly accepts it.
- The API's `--license-type commercial` filter narrows the pool but does not
  replace reading the individual license.

## Smoke test (25 Nov 2026)

Query "train whistle": 240 results. Downloaded result by basoap (CC0):
`~/workspace/yepzxbt-video-repos/smoke/345905_3217946-hq.mp3`, verified with
ffprobe: MP3 audio stream, duration 2.41s, 58,801 bytes.
