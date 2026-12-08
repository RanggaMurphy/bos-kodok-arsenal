---
name: triposr-image-to-3d
description: Turn one image into a textured 3D mesh with TripoSR (VAST-AI-Research): fast base geometry and props for Blender scenes from a reference photo or generated image. Use when a 3D scene needs a recognizable object (vehicle, furniture, product, prop) and hand-modeling it from zero would eat the session; the output is a starting mesh to clean up, re-material and rig in Blender, not a finished asset. Runs on CPU on this VM but slowly; one image at a time.
---

# TripoSR: image to 3D mesh

Upstream: https://github.com/VAST-AI-Research/TripoSR (MIT, ~7.5k stars).
Single-image 3D reconstruction (LRM-family): feed a foreground image, get a
textured mesh (OBJ/GLB) in `output/`. On an A100 it takes under a second; on
this VM's CPU it is minutes per image. That trade is still worth it for props:
a decent base mesh with plausible proportions beats a blank scene.

## Setup on this VM (INSTALLED 25 Nov 2026; see Status)

- Dedicated venv; CPU-only PyTorch wheel
  (`pip install torch --index-url https://download.pytorch.org/whl/cpu`),
  then clone the repo and `pip install -r requirements.txt`. Model weights
  (~1.2 GB) download from Hugging Face on first run.
- Known fiddly step: `torchmcubes` must build for CPU (the upstream README's
  own troubleshooting covers the `mcubes_cuda` failure). If the build fights
  back for more than ~30 minutes, stop and report rather than burning the
  session; the fallback is modeling in Blender directly.
- Run shape: `python run.py input.png --output-dir output/ --device cpu`.
  TripoSR pre-processes the foreground itself (it uses rembg internally);
  a clean, already-background-removed input (see the `rembg` skill) gives
  the best result.
- Resource rules: one image at a time, never during a Blender render, and
  watch RAM (this VM has ~8 GB total). Kill criteria: swap thrashing or a
  single image exceeding ~15 minutes.

## Workflow

1. Pick or generate the reference image: single object, plain background,
   three-quarter view if possible. Remove the background with rembg first.
2. Run TripoSR, import the mesh into the scene's Blender project.
3. Treat the mesh as a sculpt-over base: fix scale and orientation, clean
   obvious geometry artifacts, replace the baked texture with proper
   materials where the shot is close. Distant and mid-ground props can
   often ship closer to raw.
4. Save the source image next to the mesh so the asset's origin is clear.

## License and use

MIT for code and weights per upstream, so commercial use in Rangga's videos
and client work is fine. The input image's own rights still apply: only feed
images Rangga owns, generated, or has rights to.

## Status

INSTALLED and smoke-tested 25 Nov 2026. Venv
`~/workspace/tools/triposr-venv` (torch 2.15.0+cpu), repo at
`~/workspace/tools/TripoSR`, weights cached (model.ckpt is 1.68 GB, not
the ~1.2 GB estimated). torchmcubes built for CPU on the second attempt
(needs `--no-build-isolation` plus pybind11 in the venv). A real run on
the repo's example chair produced a 10,250-vert / 20,420-face mesh at
`--mc-resolution 128`; with weights cached, per-image compute was ~2.2
minutes (prep ~55s, inference ~64s, extraction ~14s). Two gotchas:
TripoSR's plain `rembg` requirement does not pull onnxruntime (the
`rembg[cpu]` extra fixed it in this venv), and the default
`--mc-resolution 256` will be notably slower than the tested 128.
