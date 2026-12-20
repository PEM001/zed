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
