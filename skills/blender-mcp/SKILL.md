---
name: blender-mcp
description: Drive a live Blender session from the agent over MCP: create and edit objects, assign materials, arrange scenes, take viewport screenshots and run bpy code through BlenderMCP (ahujasid/blender-mcp) instead of only writing blind build scripts. Use when a 3D task benefits from interactive, inspectable scene work: iterative modeling for the 3D quality upgrade, checking a scene's actual state, fixing materials or lighting in place. Needs Blender running with the BlenderMCP addon enabled and the MCP server registered with the agent runtime.
---

# Blender MCP

Upstream: https://github.com/ahujasid/blender-mcp (MIT, ~35.7k stars,
actively maintained; PyPI package renamed to `mcp-for-blender`, the command
`uvx blender-mcp` still works per upstream). A Blender addon opens a socket
server inside Blender; an MCP server (run via `uvx`) translates agent tool
calls into Blender operations: object creation/editing, materials, scene
inspection, viewport screenshots, and arbitrary bpy execution.

Why this exists next to the house build-script workflow: build.py scripts are
write-and-pray. Blender MCP lets the agent look at the scene between steps,
which is what the v2 quality mandate (modeling, materials, lighting, rig)
actually needs. Keep using scripts for reproducible full-scene builds; use
MCP for iteration, inspection and repair.

## Setup on this VM (INSTALLED 25 Nov 2026; see Status)

- Blender is already here: `~/workspace/tools/blender-4.2.3-linux-x64/blender`,
  always launched through the project wrapper that sets the Mesa EGL stack
  (see the railway-buggy `run_blender.sh` pattern). Never run a second heavy
  Blender job alongside a render.
- Steps: (1) install `uv` (official astral installer), (2) download the addon
  from the GitHub repo and install it into Blender's addons, enable
  "Interface: BlenderMCP", (3) register the MCP server with the agent runtime
  (parent-side connector config; command: `uvx blender-mcp`), (4) start
  Blender with the addon and confirm the socket connects before promising
  interactive control.
- House caution: prefer the manual addon install from the repo over any
  one-line pipe-to-shell installer; if an installer script is ever used, read
  it first. The addon's optional integrations (Poly Haven assets are free;
  Hyper3D/Rodin generation is an external paid service) stay OFF unless
  Rangga explicitly approves them. Check the addon's telemetry setting at
  install time and turn it off.
- Headless note: the addon expects a live Blender process. On this VM that
  means a Blender instance kept running under the Mesa wrapper for the work
  session, not the one-shot background renders the railway pipeline uses.

## Workflow

1. Start (or confirm) the Blender session and MCP connection; screenshot the
   viewport before changing anything.
2. Work in small steps: build or edit one element, screenshot, judge against
   the reference, then continue. This inspect loop is the entire point.
3. Save the .blend into the project's own folder (`final/`, `simpenan/`,
   `arsip/` rules apply) and note the steps taken so the result is
   reproducible as a script later if it becomes a template.
4. Renders still go through the normal pipeline; MCP is for building and
   fixing scenes, not a render farm shortcut.

## Status

INSTALLED and verified end to end 25 Nov 2026. Addon 2.0 (protocol 16)
installed manually into Blender 4.2.3 and enabled, telemetry consent off,
all paid-integration API keys empty (Hyper3D/Rodin OFF). MCP server
`mcp-for-blender` 2.3.1 runs from the pinned venv
`~/workspace/tools/blender-mcp-venv/`; the connector is registered as
`custom.blender-mcp` (see its CONNECTOR.md for the launch recipe under
xvfb, the client commands, and the allowed/blocked tool list; the paid
generation tools are blocked in the client). Socket ping and live
`get_scene_info` / `get_addon_status` calls returned real data. The
railway render was stopped by Rangga before this install, so no render
gate applies anymore. Stills-level scene work is proven; a full
production session has not been run yet.
