---
name: demucs
description: Separate a mixed audio track into stems (vocals, drums, bass, other) with Demucs (facebookresearch/demucs, HTDemucs models): pull a clean vocal or an instrumental bed out of a finished mix for edits, karaoke-style captions, dialogue cleanup and remix work in the video editing service. Use when the source audio only exists as a mix and the edit needs one layer changed without the others. CPU-feasible for short segments on this VM; segment first, never feed it an hour of audio.
---

# Demucs: audio stem separation

Upstream: https://github.com/facebookresearch/demucs (MIT, ~10.4k stars);
install from PyPI (`pip install demucs`, v4 line). One command:
`demucs -n htdemucs --two-stems=vocals track.wav` writes separated stems
to `separated/htdemucs/<name>/`. Drop `--two-stems` for the full
vocals/drums/bass/other split.

## Setup on this VM (INSTALLED 25 Nov 2026; see Status)

- Needs PyTorch (CPU wheel). Share the TripoSR venv if it exists; the
  htdemucs model (~80 MB) downloads on first run.
- Speed reality: separation runs slower than realtime on 1.5 cores. Cut
  the needed window out with ffmpeg-skill first (lossless where possible),
  separate the segment, then place the stem back in the edit. A 30-second
  clip segment is a coffee break; a full song is a long wait; a VOD is
  out of the question.
- Keep the original mix untouched in the job folder; stems are derived
  assets and get regenerated, not archived as masters.

## Workflow

1. Identify what the edit actually needs: usually "voice without the
   music" (dialogue rescue) or "music without the voice" (instrumental
   bed under new narration). Two-stems mode is faster and enough for both.
2. Segment, separate, then listen to the stem before using it: separation
   artifacts (watery cymbals, ghost vocals) hide in quiet passages.
3. Reassemble in ffmpeg-skill (audio tools: replace, duck, loudness) and
   run the normal platform check on the final export.

## Rights note

The tool is MIT and fine for commercial work. The audio it processes is
not automatically fine: only separate tracks the client owns or has
rights to edit. Never use Demucs to strip vocals from commercial music
for re-upload; that is a rights problem, not a technical one.

## Status

INSTALLED and smoke-tested 25 Nov 2026: demucs 4.1.0 in the shared
TripoSR venv (`~/workspace/tools/triposr-venv`), htdemucs weights cached
in `~/.cache/torch`. A 6-second synthetic mix separated into
vocals/no_vocals WAVs in ~25 seconds of CPU time (slower than realtime,
as warned above). Run shape:
`~/workspace/tools/triposr-venv/bin/python -m demucs -n htdemucs [--two-stems=vocals] -o <outdir> <file>`.
