---
name: rembg
description: Remove image backgrounds automatically with rembg (danielgatis/rembg): single images, whole folders in batch, or a small HTTP server, producing transparent PNG/WebP cutouts. Use for product shots (Rangga Game listings, client promos), thumbnail subjects, sticker and overlay assets, channel graphics, and for preparing clean foreground images before TripoSR 3D reconstruction. CPU-only ONNX inference; no GPU, account or API key needed.
---

# rembg: background removal

Upstream: https://github.com/danielgatis/rembg (MIT, ~25.7k stars,
actively maintained). The workhorse cutout tool: `rembg i in.png out.png`
for one image, `rembg p input_dir output_dir` for a batch. Models are
downloaded on first use; the default `u2net` (~176 MB) is the house default.

## Setup on this VM (INSTALLED 25 Nov 2026; see Status)

- `pip install rembg[cpu]` into a venv (or the shared media-tools venv if
  one exists by then). First run downloads the model to `~/.u2net/`.
- CPU cost is seconds per typical image; a batch of hundreds is fine as a
  queued background job, but never during a Blender render.
- Model choice is a license decision, not just quality: `u2net` and
  `u2netp` are Apache-2.0 and safe for paid work. Some newer models offered
  by rembg (the BiRefNet family and others) carry their own terms; check
  the specific model's license before using it on a client's product.
  When in doubt, ship the u2net result.

## Workflow

1. Run rembg on the source; never overwrite the original.
2. Actually look at the cutout (edges around hair, glass, wheels and thin
   parts are where it fails). A bad edge on a thumbnail is visible to
   everyone; re-run with an alpha-matting pass (`-a` with tuned
   thresholds) or pick a different source photo rather than shipping a
   chewed edge.
3. For product shots, follow the smb-product-shots flow: cutout first,
   then background, polish and caption decisions belong to that skill.
4. For TripoSR input prep, export the cutout on a plain contrasting
   background as well as the transparent version; TripoSR's own
   preprocessing expects a clear foreground.

## Status

INSTALLED and smoke-tested 25 Nov 2026 in
`~/workspace/tools/rembg-venv`, pinned to `rembg[cpu,cli]==2.0.69` (the
version the TripoSR venv also uses; the latest 2.0.88 CLI run
OOM-killed twice on this VM on a 1920x1280 image, cause not isolated,
so the proven version was pinned). u2net model cached in `~/.u2net`.
Library API and CLI both verified on the real Buggy reference
(1920x1280, clean alpha). CLI caveat on this VM: prefix commands with
`NO_PROXY=localhost,127.0.0.1 no_proxy=localhost,127.0.0.1`, because the
VM's global NO_PROXY contains a bare `::1` entry that crashes the httpx
parser gradio loads at CLI import. The library API needs no prefix.
