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
The GPUI WARP fallback implementation is committed. Both the GPUI D3D11 renderer and the Zed application **passed Windows x64 compile checks**, and a complete Windows x64 Release build **succeeded**. The build is published as a GitHub Actions artifact. Startup/performance on the target PC remain untested.

## Implementation update (2026-12-20)

The first code implementation is committed:

- GPUI fork branch: https://github.com/PEM001/gpui/tree/warp-fallback
- GPUI implementation commit: `5f87e5675cc07f8bf4822870874c5341df482bde`
- Changed files:
  - `crates/gpui_renderer_d3d11/src/directx_devices.rs`: preserve hardware-first selection; terminate DXGI adapter enumeration cleanly; explicitly call `D3D11CreateDevice` with `D3D_DRIVER_TYPE_WARP` when no hardware adapter passes the existing StructuredBuffer check; check the same required feature on WARP; retrieve the WARP DXGI adapter for the existing presentation path; log the selected renderer.
  - `crates/gpui_renderer_d3d11/Cargo.toml`: enable the base DXGI interface feature needed for `IDXGIDevice`.

The Zed branch pins all eight GPUI git dependencies to the fork commit above. This is source-level wiring; it is not yet a working binary.

## GPUI Windows compile check — passed

- Workflow: https://github.com/PEM001/gpui/actions/runs/50572569889
- Workflow file: https://github.com/PEM001/gpui/blob/warp-fallback/.github/workflows/windows-d3d11-check.yml
- Commit containing workflow: `2e8f4073cc9895f588e79e26a22daeb4745eff2b`
- Runner: `windows-2022`
- Command: `cargo check --locked -p gpui_renderer_d3d11 --target x86_64-pc-windows-msvc`
- Result: **success**. Checkout, Rust toolchain identification, and the D3D11 renderer compile step all completed successfully.

This confirms the modified GPUI D3D11 renderer compiles for Windows x64. It does not test actual WARP rendering, create a Zed executable, or measure performance.

## Zed Windows compile check — queued / not yet observed

A second workflow has been added to the Zed investigation branch:

- Workflow file: https://github.com/PEM001/zed/blob/legacy-gpu-investigation/.github/workflows/windows-zed-check.yml
- Commit: `e368456b698cadcb0be4a3958147476e0cab0c75`
- Runner: `windows-2022`
- Command: `cargo check --locked -p zed --target x86_64-pc-windows-msvc`
- Trigger: push or pull request to `legacy-gpu-investigation`, or manual dispatch.

No run had been reported for this commit at the time of this update. The next step is to observe this check. If it passes, proceed to a full Windows release build and upload the executable as a GitHub Actions artifact. If it fails, inspect the job logs and fix the build errors before attempting packaging.


## Zed Windows Release build — passed

- Workflow: https://github.com/PEM001/zed/actions/runs/50574215190
- Commit: `1289e298cf4c6f164510daf16c2e21cd18873753`
- Command: `cargo build --locked --release -p zed --target x86_64-pc-windows-msvc`
- Result: **success** (Windows x64 Release build completed).
- Artifact: `zed-windows-x64-warp-fallback` (GitHub Actions artifact ID `17346398809`, approximately 130.5 MiB).
- SHA-256: `c86b28f134e1f2834523f6aeb78a14045c6c774f34b6c8368490679eb7508c11`
- Artifact page: https://github.com/PEM001/zed/actions/runs/50574215190

The artifact is a real compiled build, but it has not yet been run on the GeForce 9500 GT machine. WARP is CPU-based, so usability and performance are still unknown. Download it from the workflow run's Artifacts section while it remains available (retention ends 2027-01-03).
