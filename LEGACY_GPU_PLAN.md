# Legacy GPU compatibility investigation

## Target hardware
- NVIDIA GeForce 9500 GT (Direct3D 10-class hardware; does not provide the D3D feature set required by the current GPUI Windows renderer)
- Intel Pentium Dual-Core E5700
- 8 GB RAM
- Windows 10 64-bit

## Findings
- This repository is a fork of `zed-industries/zed`.
- The Zed workspace originally pinned GPUI to commit `ae352876787d0f3ec39592b7ba8fc6186eb4700e`.
- At that pinned GPUI revision, the Windows platform enables the `d3d11` feature by default.
- GPUI's D3D11 device creation requests feature levels 11.1, 11.0, and 10.1, then explicitly rejects devices that do not support the D3D10.x compute-shader / structured-buffer capability.
- The GeForce 9500 GT is below that minimum. Changing a Zed startup check or merely switching a DirectX version will not make this GPU satisfy the renderer's requirements.

## Recommended engineering path
1. Keep this fork's `main` branch untouched.
2. First test whether Windows' Microsoft WARP D3D11 software adapter can create the required feature level on this Windows 10 installation. This is a compatibility test, not a performance promise; the E5700 may render slowly.
3. If WARP launches, benchmark editor idle, typing latency, scrolling, and large-file behavior before investing in a permanent fallback.
4. If WARP is too slow, investigate a minimal GPUI software-rendering backend or a legacy OpenGL backend. This is a substantial GPUI project: it must implement text, clipping, compositing, surfaces, and presentation, not just replace one API call.
5. Do not downgrade the whole Zed codebase or change the GPUI pin blindly. The current renderer has real D3D11 hardware requirements.

## Acceptance criteria
- App opens without the unsupported-GPU dialog.
- No Microsoft Basic Render Driver / adapter-selection failure.
- Typing and scrolling remain usable on the target CPU.
- No regression on supported modern GPUs; legacy fallback is opt-in or selected only after capability detection.

## Status
A WARP fallback implementation is committed to the GPUI fork and wired into the Zed investigation branch. **It has not yet passed a Windows compile check, and no Zed binary has been built or run.** The next gate is the Windows D3D11 renderer compile check described below.

## Implementation update (2026-12-20)

The first code implementation is committed, but it has **not yet been compiled or run**:

- GPUI fork branch: https://github.com/PEM001/gpui/tree/warp-fallback
- GPUI implementation commit: `5f87e5675cc07f8bf4822870874c5341df482bde`
- Changed files:
  - `crates/gpui_renderer_d3d11/src/directx_devices.rs`: preserve hardware-first selection; terminate DXGI adapter enumeration cleanly; explicitly call `D3D11CreateDevice` with `D3D_DRIVER_TYPE_WARP` when no hardware adapter passes the existing StructuredBuffer check; check the same required feature on WARP; retrieve the WARP DXGI adapter for the existing presentation path; log the selected renderer.
  - `crates/gpui_renderer_d3d11/Cargo.toml`: enable the base DXGI interface feature needed for `IDXGIDevice`.

The Zed branch now pins all eight GPUI git dependencies to the fork commit above. This is source-level wiring only. A successful compile, Windows binary, startup, and performance comparison are still outstanding. Do not treat the current commits as a working Zed build until those checks pass.

## Windows compile-check workflow

A GitHub Actions workflow has now been added to the GPUI fork:

- Workflow file: https://github.com/PEM001/gpui/blob/warp-fallback/.github/workflows/windows-d3d11-check.yml
- Workflow commit: `2e8f4073cc9895f588e79e26a22daeb4745eff2b`
- Runner: `windows-2022`
- Command: `cargo check --locked -p gpui_renderer_d3d11 --target x86_64-pc-windows-msvc`
- Triggers: pushes and pull requests to `warp-fallback`, plus manual dispatch.

At the time of this update, GitHub has not reported a workflow run for that commit. Therefore the compile result is still **pending**, not passed. The workflow can be inspected in the GitHub Actions tab of the GPUI repository and manually started with **Run workflow** if it does not start automatically.
