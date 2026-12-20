# Windows OpenGL renderer investigation

## Status: feasibility established, Windows backend not yet implemented

This branch is an investigation only. It does not claim to provide an OpenGL-enabled Zed executable.

## Hardware relevance

The NVIDIA GeForce 9500 GT is a legacy GPU for which OpenGL 3.3 is a plausible hardware-accelerated target. The installed NVIDIA driver is present, but the user's Zed startup dialog reports Microsoft Basic Render Driver. This is consistent with the current Windows GPUI path failing its D3D11 hardware capability checks and falling back to WARP.

An OpenGL 3.3 context on the NVIDIA driver could avoid WARP and use the 9500 GT directly. This must be verified on the user's machine by querying the actual GL vendor/renderer/version strings. The advertised API level alone is not proof that Zed's renderer will work.

## Community OpenGL 3.3 fork: what it actually supports

The community branch `z3r0n3br4instorm/zed:gl33-backend` is useful reference material, but it is **not a Windows OpenGL implementation**.

Its README explicitly describes the OpenGL 3.3 backend and its build/runtime notes for Linux. Its native WGPU instance uses `VULKAN | GL`; it does not add a Windows OpenGL window/surface backend. The Windows platform in that repository still uses its legacy `gpui_windows` DirectX renderer. Therefore, copying its branch or binary cannot solve this Windows machine's problem.

Relevant upstream reference:
- https://github.com/z3r0n3br4instorm/zed/tree/gl33-backend
- https://github.com/z3r0n3br4instorm/zed/blob/gl33-backend/README.md

## Current GPUI architecture in PEM001/gpui

The pinned GPUI fork used by this Zed branch has two separate pieces:
- `gpui_renderer_wgpu`: a WGPU renderer that already contains an OpenGL-compatible texture-backed instance-data path for GL adapters that lack shader storage buffers.
- `gpui_platform_windows`: its window graphics abstraction is currently hard-wired to `gpui_renderer_d3d11::D3D11Session`. The `WindowGraphics` enum, renderer creation, resize, draw, recovery, atlas, and GPU-spec methods dispatch only to D3D11.

The WGPU renderer is not currently connected to the Windows window lifecycle. Enabling the WGPU GLES feature alone would only compile/enable a backend; it would not cause Windows Zed windows to use it.

## Why the existing GL 3.3 shader path matters

The current WGPU renderer's `WgpuContext::requires_texture_instance_data` already selects a texture-backed path for GL adapters that do not expose suitable storage-buffer support. This is the important compatibility technique for GL 3.3-class hardware: it avoids requiring OpenGL 4.3 shader-storage buffers.

This is encouraging for the 9500 GT, but it does not establish that the full renderer can initialize and present on Windows.

## Required Windows implementation

A real Windows GL route needs all of the following:

1. Enable WGPU's GLES backend for the Windows target in the renderer dependency configuration.
2. Add a WGPU graphics session to `gpui_platform_windows` alongside D3D11, with explicit backend selection so the test build can force GL rather than silently choose DX12 or software rendering.
3. Create a WGPU surface from the Win32 window's raw window/display handles and keep its lifetime/recreation aligned with the HWND lifecycle.
4. Route renderer creation, draw, resize, presentation, atlas, GPU specs, and device-loss recovery through the WGPU renderer.
5. Ensure GL adapter selection prefers the NVIDIA hardware adapter and rejects CPU/software adapters for this experiment.
6. Add a Windows CI compile check and a runtime diagnostic that prints WGPU backend, adapter name, vendor/device IDs, and OpenGL driver details.
7. Build a complete Zed package and test it on the actual GeForce 9500 GT PC.

## Acceptance criteria

- Startup logs identify NVIDIA GeForce 9500 GT and WGPU backend GL (not D3D11 WARP, Microsoft Basic Render Driver, or a CPU adapter).
- No unsupported-GPU dialog.
- Text, glyph atlases, transparency, resize, multiple windows, and presentation all work.
- Performance is measured on the user's PC. A successful compile or CI run alone is not acceptance.

## Safe implementation strategy

Do not replace the working WARP branch or change its default renderer. Keep the OpenGL experiment isolated behind an explicit build feature/environment switch until it passes hardware validation. The previous OpenGL community build tested by the user showed the same startup dialog; a new build must prove which adapter/backend it actually selected before being called a fix.

## Follow-up source inspection: concrete integration blockers

A deeper inspection of the exact pinned GPUI fork confirms that this is not a one-line feature switch. The following implementation details must be addressed before a Windows GL build can be considered safe:

- gpui_platform_windows/src/graphics.rs defines GraphicsSession as the D3D11 session alias and GraphicsRenderer as a D3D11-only renderer enum. All renderer operations (recovery, drawable state, resize, draw, atlas, GPU specs, and test image capture) are dispatched there.
- gpui_platform_windows/src/platform.rs::attach_gpu constructs the D3D11 session, installs its device-monitor callback, stores WindowGraphics::D3D11, and starts the platform vsync/device-monitor thread. A WGPU path needs an explicit lifecycle design; simply constructing a WgpuRenderer per window would not replace this session-level responsibility.
- gpui_platform_windows/src/window.rs constructs the renderer from an HWND before the WindowsWindow wrapper (which implements HasWindowHandle and HasDisplayHandle) exists. WGPU's WgpuRenderer::new requires a type implementing both raw-handle traits, plus Debug + Send + Sync + Clone + 'static. A dedicated safe Win32 surface-owner wrapper is therefore required; the existing SafeHwnd only wraps HWND and does not implement those traits.
- The WGPU renderer's public API differs from the D3D11 abstraction: it uses update_drawable_size, draw returns a boolean rather than Result, exposes destroy, and has its own recovery API requiring raw window handles. The Windows abstraction must translate these semantics and correctly handle device-loss/redraw scheduling.
- The native WGPU context currently creates instances for VULKAN | GL; it does not provide a Windows platform-level force-GL-only policy. A dedicated backend preference must be threaded into instance creation and adapter selection so a test build cannot silently choose another backend.
- The WGPU renderer's surface configuration and presentation path must be validated against the existing Windows HWND styles and DirectComposition behavior. This needs real Windows runtime testing, not just a successful cargo check.

### Updated implementation decision

Do not wire an experimental renderer into the existing D3D11 window lifecycle by making superficial enum/Cargo changes. That would risk a build that compiles but fails at window creation, presentation, resize, or device recovery. The correct next implementation unit is a separate, opt-in WGPU/GL Windows graphics session with a Win32 raw-handle owner, explicit GL-only adapter selection, and a complete lifecycle adapter. Keep the existing D3D11/WARP path unchanged until that unit passes Windows CI and hardware testing.

## Implementation progress: isolated WGPU/OpenGL groundwork

A separate GPUI branch, `PEM001/gpui:windows-opengl-backend`, is now being used so the earlier D3D11/WARP work remains untouched.

Changes made in that GPUI branch:
- Enabled WGPU's GLES feature for non-Linux native targets, including Windows.
- Added an opt-in `opengl` feature to `gpui_platform_windows` that brings in `gpui_renderer_wgpu`.
- Added an explicit WGPU context constructor that creates a GL-only instance, rejects CPU/software adapters, and logs the selected adapter name and PCI IDs.
- Added `WgpuRenderer::new_gl`, including sharing the created GL context across additional compatible window surfaces.
- Added a Windows GitHub Actions compile workflow for the WGPU renderer and Windows platform's opt-in OpenGL feature.

GPUI branch:
- https://github.com/PEM001/gpui/tree/windows-opengl-backend

Current compile workflow:
- https://github.com/PEM001/gpui/actions/runs/50588308231

This is real renderer-level code, but it is **not yet a working Windows Zed backend**. The Windows platform still needs its Win32 raw-window-handle owner, graphics-session integration, draw/resize/presentation dispatch, and device-loss lifecycle. The new constructor also needs Windows CI validation before further integration. No downloadable OpenGL Zed build is claimed at this stage.


## Implementation progress: Windows platform wiring and Zed dependency

The GPUI OpenGL branch now includes the Win32 raw-window/display handle implementation, an OpenGL-only graphics session and renderer dispatch for creation, draw, resize, atlas, GPU specs, and a draw-time device-loss recovery attempt. The public `gpui_platform` crate forwards the opt-in `opengl` feature while preserving D3D11 as its default feature.

The Windows workflow now checks all three layers:
- `gpui_renderer_wgpu` with Windows GLES.
- `gpui_platform_windows` with OpenGL and no default features.
- The public `gpui_platform` facade with OpenGL only.

All three checks passed on GPUI commit `c6f33abaffdaf1fef90c8142934e19b82ebcf98f`:
- https://github.com/PEM001/gpui/actions/runs/50589316076

The Zed investigation branch now points all eight GPUI git dependencies at that commit, updates the matching Cargo.lock source revisions, and enables the `opengl` feature on the workspace `gpui_platform` dependency. These changes are on:
- https://github.com/PEM001/zed/tree/opengl-windows-investigation

The Zed-side dependency update has not yet been validated by a Windows Zed build. The GPUI CI run is a compile check, not a runtime test. In particular, OpenGL device monitoring is currently a no-op in the platform vsync monitor and recovery is attempted from the draw path; this still needs runtime validation. The 9500 GT must be confirmed in startup logs as the selected GL adapter before treating the original GPU error as fixed. No installer or tested executable is available yet.


## Draft Zed integration PR

A draft pull request has been opened to expose the dependency/feature integration for review and validation:
- https://github.com/PEM001/zed/pull/1

The PR is deliberately marked **Draft** and must not be merged as a finished fix. No GitHub Actions runs or commit status checks were reported for the Zed PR head at the time of this update. The successful Windows compile evidence currently applies to the GPUI renderer/platform checks only, not to the full Zed executable.


## Windows Zed CI added

A dedicated Windows 2022 workflow has now been added to the OpenGL investigation branch:
- Workflow: https://github.com/PEM001/zed/blob/opengl-windows-investigation/.github/workflows/windows-opengl-build.yml
- It uses the repository-pinned Rust 1.100.0 toolchain and the Windows MSVC target.
- Before compiling, it inspects the resolved Cargo feature tree and fails if `gpui_platform_windows/d3d11` is enabled or if `opengl` is absent. This guards against the renderer silently selecting D3D11 when the experiment intends to use GL only.
- It then runs `cargo check --package zed --target x86_64-pc-windows-msvc` for the complete Zed application.

The workflow is configured for pull requests and pushes to this investigation branch. GitHub has not reported a workflow run for the latest commit yet, so the full Zed compile is still **unverified**. The successful GPUI checks remain the only passing Windows compile evidence. This workflow does not claim a working executable or hardware validation.
