---
name: youtube-source-tools
description: Fetch YouTube source material for the clipping and research lanes: download video, audio, subtitles and metadata with yt-dlp, and pull timed transcripts without an API key with youtube-transcript-api. Use when a job needs the actual file (a creator's own VOD for clipping, a reference video for study) or the text of a video (moment hunting by keyword, quote checking, subtitle drafting, competitor format research). Both tools are installed in a dedicated venv on this VM.
---

# YouTube source tools: yt-dlp + transcript API

Upstreams: https://github.com/yt-dlp/yt-dlp (Unlicense, ~210k stars) and
https://github.com/jdepoix/youtube-transcript-api (MIT, ~8.7k stars).

## Setup on this VM (INSTALLED 25 Nov 2026)

- Venv: `~/workspace/tools/youtube-tools-venv` with both packages
  (yt-dlp 2026.11.23 at install; transcript API import-verified).
- Binaries: `~/workspace/tools/youtube-tools-venv/bin/yt-dlp` and the
  Python API via that venv's interpreter. The system Python is PEP 668
  externally managed; do not pip-install into it.
- yt-dlp breaks when YouTube changes its player; when downloads start
  failing with signature/403-style errors, update first:
  `~/workspace/tools/youtube-tools-venv/bin/pip install -U yt-dlp`.
  A monthly refresh keeps it boring.

## Workflow

1. Transcript before download when the job is research: fetch the timed
   transcript (`YouTubeTranscriptApi().fetch(video_id)` from the venv
   Python, or list available languages first), search the text for the
   moments that matter, and only download the segments the edit needs.
   This is the fast path for moment hunting in long VODs.
2. Download with intent: pick the format the edit needs
   (`yt-dlp -f` listing first), keep the source file in the job folder
   with its video id in the filename or a sidecar note, and hand the file
   to clipper-pipeline / ffmpeg-skill for the actual edit.
3. Auto-generated captions are a draft, never gospel: names and slang are
   routinely wrong. Anything quoted on screen gets checked against the
   audio (whisperx-word-timing for word-level certainty).

## Rights rules (house, non-negotiable)

- Download only footage Rangga has the right to clip: the creator's own
  streams/uploads under the standing clipping arrangements, his own
  channels, or material a client supplied for their edit.
- Transcripts are for research, timing and drafting. Never republish a
  transcript wholesale as if it were our content.

## Status

Installed and verified 25 Nov 2026 from the satyaXBT tool roundup
research (yt-dlp `--version` = 2026.11.23; transcript API import OK).
Live-download behaviour against current YouTube still to be proven on
the first real job.
