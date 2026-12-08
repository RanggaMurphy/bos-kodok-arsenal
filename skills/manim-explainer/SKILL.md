---
name: manim-explainer
description: Render precise animated diagrams and explanations with Manim Community (the 3Blue1Brown engine). Use when an explainer video needs exact, code-drawn animated diagrams (load paths, mechanisms, formulas, geometry, step-by-step build-ups) instead of AI stills with zoom/pan.
---

# Manim Explainer — precise animated diagrams

Manim Community v0.22.1 (https://github.com/ManimCommunity/manim) renders
animations from Python scene code. Unlike AI-generated stills, every element
is exactly where the code puts it: arrows follow real paths, parts move in
sync, labels stay put. That makes it the right tool for the diagram-heavy
beats of explainer videos — the load-path and mechanism breakdowns in the
bridge documentary are the template case.

## Install (already done on this VM)

- venv: `~/workspace/tools/manim-venv`
- System libs present and verified: cairo 1.18.0, pango/pangocairo 1.52.1,
  ffmpeg 8.1.2. `pycairo` and `manimpango` built from wheels/sdist against
  them without errors.

## Usage

Write a scene file, then render:

```bash
~/workspace/tools/manim-venv/bin/manim render -ql --media_dir <dir> scene.py SceneName   # draft (480p15)
~/workspace/tools/manim-venv/bin/manim render -qh --media_dir <dir> scene.py SceneName   # final (1080p60)
```

Output lands in `<dir>/videos/<file>/<quality>p<fps>/<SceneName>.mp4`.

Scene skeleton:

```python
from manim import *

class SquareToCircleLabeled(Scene):
    def construct(self):
        square = Square(side_length=2.5, color=BLUE)
        label = Text("Square", font_size=36).next_to(square, DOWN)
        self.play(Create(square), Write(label))
        self.play(Transform(square, Circle(radius=1.6, color=TEAL)))
```

## When to use / not use

- Use for: diagrams that must be physically/structurally correct, animated
  build-ups and tear-downs, formulas, charts that draw themselves, anything
  where "the arrow points the wrong way" would be a defect.
- Not for: organic/character scenes, painterly style work — that's the
  99-style library (lemo-opuscar) and the other video pipelines.
- Manim clips are building blocks: render the diagram as its own clip, then
  composite it into the main edit (ffmpeg/Remotion) with VO and subtitles.

## Smoke test (25 Nov 2026)

Scene `SquareToCircleLabeled` (square morphs to circle, labels transform
along): rendered 4 animations at `-ql`. Output verified with ffprobe:
`~/workspace/yepzxbt-video-repos/smoke/manim-test.mp4` — H.264 video stream,
854×480, duration 2.93s, 30,627 bytes. Scene source kept beside it as
`manim_scene.py`.
