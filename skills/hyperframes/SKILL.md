---
name: hyperframes
description: Render MP4 video from HTML, CSS and JavaScript compositions with HyperFrames (HeyGen): web-style motion graphics, title cards, lower thirds, data overlays and promo pages turned into video, authored directly as markup instead of React. Use when a video graphic is naturally a web page (text layout, charts, UI mockups, kinetic type) or when a client promo needs a fast one-off animated graphic. Remotion stays the tool for template-driven, data-heavy programmatic series; HyperFrames is the lighter path for single compositions.
---

# HyperFrames

Upstream: https://github.com/heygen-com/hyperframes (Apache-2.0, ~89.8k
stars, pushed daily). Write a composition in HTML/CSS/JS, render it to MP4.
The repo ships agent integrations in-tree (`.claude/`, `.claude-plugin/`,
`.codex/` directories verified 25 Nov 2026), including Claude Code skills,
so the agent authors compositions in the tool's own idiom rather than
improvising.

## Setup on this VM (INSTALLED 25 Nov 2026; see Status)

- Node, npm/npx and ffmpeg are already installed. Install HyperFrames in a
  tools directory per the upstream README (`npm install` of the project /
  CLI); first run downloads a headless Chromium (~150 MB), which is why the
  install waits for the render to finish.
- CPU rendering is fine: frames are captured from the headless browser and
  encoded with ffmpeg. On 1.5 cores keep compositions short (seconds, not
  minutes) and render at the delivery resolution, not above it.

## Workflow

1. Decide the graphic's job in the edit (title, overlay, explainer card,
   promo). If it belongs to a repeatable series template, use Remotion
   instead and say why.
2. Author the composition at the target aspect (9:16 for Shorts/Reels
   work, 16:9 for long-form), with the platform safe zones from
   ffmpeg-skill in mind: nothing important in the bottom/right UI bands.
3. Render to MP4, then hand off to ffmpeg-skill for compositing, captions,
   loudness and the final platform check, exactly like any other asset.
4. Keep the composition source in the job folder; a graphic that cannot be
   re-rendered from source is a future dead end.

## License and use

Apache-2.0, so commercial use in Rangga's channel and paid client work is
fine. Fonts and stock assets used inside a composition keep their own
licenses; stick to the house font set unless a client supplies theirs.

## Status

INSTALLED and smoke-tested 25 Nov 2026: npm package `hyperframes`
0.9.94 in `~/workspace/tools/hyperframes`; a blank example composition
rendered to a valid 1920x1080 / 10s MP4 (test project kept at
`~/workspace/tools/hyperframes-smoke`). Three VM gotchas, all mandatory:
(1) `/tmp` is a 512 MB tmpfs and renders refuse to run there, always set
`TMPDIR=$HOME/workspace/tools/hf-tmp`; (2) HyperFrames refuses to
install its browser into the group-writable `~/.cache` (and
HYPERFRAMES_CACHE_DIR does not rescue it on this VM), so point
`HYPERFRAMES_BROWSER_PATH` at the full Chrome already on the VM:
`/home/hatch/.cache/puppeteer/chrome/linux-157.0.8103.50/chrome-linux64/chrome`;
do not chmod `~/.cache` for it, other services share that cache;
(3) with that full Chrome it renders by screenshot capture on software
GL: works, slower (10s blank draft took ~40s wall).
