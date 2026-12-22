# Windows OpenGL renderer investigation

## Current status: Windows OpenGL Zed executable built; hardware validation pending

The experimental Windows OpenGL path is now wired through the GPUI Windows platform and Zed dependency configuration. A complete Windows x86_64 Zed executable has been built successfully in GitHub Actions with OpenGL enabled and D3D11 disabled for this experiment. The executable is uploaded as a short-lived workflow artifact.

This is a successful compile and packaging milestone, **not yet proof that the application runs correctly on the target GeForce 9500 GT**. Runtime adapter selection, rendering, presentation, and performance still require testing on the actual PC.

## Hardware relevance

The target GPU is an NVIDIA GeForce 9500 GT with an installed NVIDIA driver. OpenGL 3.3-class hardware acceleration is the intended target. The decisive runtime check is that startup diagnostics identify the NVIDIA GPU and GL backend, rather than Microsoft Basic Render Driver or a CPU/software adapter.

## Implementation

The GPUI fork branch `PEM001/gpui:windows-opengl-backend` contains:
- WGPU GLES enabled for Windows.
- An opt-in `opengl` feature for the Windows platform.
- A GL-only WGPU context constructor that rejects CPU/software adapters and logs adapter identity.
- A `WgpuRenderer::new_gl` constructor.
- Win32 raw-window/display handle support.
- An OpenGL graphics session and renderer dispatch for creation, draw, resize, atlas, GPU specs, and a draw-time device-loss recovery attempt.
- Feature forwarding through the public `gpui_platform` crate, while D3D11 remains the default feature.

GPUI Windows checks passed:
- https://github.com/PEM001/gpui/actions/runs/50589316076

The Zed branch `opengl-windows-investigation` points all eight GPUI git dependencies to GPUI commit `c6f33abaffdaf1fef90c8142934e19b82ebcf98f`, updates Cargo.lock, and enables the opt-in OpenGL feature.

## Windows Zed build result

Workflow:
- https://github.com/PEM001/zed/actions/runs/50593413750
- Workflow commit: `0c7d3bdc888cf89bd59726c39e5eb1d5983cdedb`
- Target: `x86_64-pc-windows-msvc`

All workflow steps completed successfully:
1. Verified OpenGL is enabled and D3D11 is not.
2. Compiled the complete Zed application.
3. Built the Windows Zed release executable.
4. Uploaded the artifact.

Artifact:
- Name: `zed-windows-opengl-x86_64`
- Artifact ID: `17354998879`
- Size: 139,418,039 bytes
- Expires: 2026-12-27 08:06:32 UTC
- Download: https://github.com/PEM001/zed/actions/runs/50593413750

GitHub may require the repository account to be signed in to download workflow artifacts. The artifact is temporary and should be downloaded before its expiration.

## Required runtime validation

The build is experimental. On the target PC, verify:
- Startup logs identify WGPU backend GL and NVIDIA GeForce 9500 GT (including vendor/device identifiers).
- The unsupported-GPU dialog no longer appears.
- Windows display, resize, text/glyph rendering, transparency, and presentation work.
- Performance is acceptable and the renderer is not using a software adapter.

The OpenGL device monitor in the current platform integration is still a no-op; recovery is attempted from the draw path. Device-loss handling and multi-window behavior therefore need particular scrutiny.

## Draft pull request

- https://github.com/PEM001/zed/pull/1

The PR remains **Draft** and must not be merged as a finished fix until runtime testing on the GeForce 9500 GT succeeds. The existing default D3D11 path is intended to remain unchanged.

## Earlier investigation notes

The community branch `z3r0n3br4instorm/zed:gl33-backend` is a Linux OpenGL reference, not a Windows OpenGL solution. Its Windows platform still uses DirectX.

The earlier WARP experiment is separate and did not solve the target machine's startup/performance problem. This OpenGL branch is intended to select the NVIDIA GL hardware backend directly and reject software adapters.
