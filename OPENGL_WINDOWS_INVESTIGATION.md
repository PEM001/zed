# Windows OpenGL renderer investigation

## Current finding

This branch is an investigation only. It does not claim to provide an OpenGL-enabled Zed executable.

The current Windows GPUI platform in the pinned GPUI fork is explicitly wired to D3D11:

- `crates/gpui_platform_windows/Cargo.toml` exposes a `d3d11` feature and enables it by default.
- `crates/gpui_platform_windows/src/graphics.rs` aliases `GraphicsSession` to `gpui_renderer_d3d11::D3D11Session`, creates a `D3D11Renderer`, and dispatches draw/resize/recovery to that renderer.
- `crates/gpui_platform/src/gpui_platform.rs` selects `WindowsPlatform` for Windows.
- `gpui_renderer_wgpu` is not currently wired into the Windows window graphics path. Its manifest enables GLES explicitly for Linux/FreeBSD, while the Windows target uses the default WGPU feature set.

Therefore, setting a Cargo feature or environment variable cannot switch this Windows build to OpenGL. A real port needs a Windows OpenGL context/surface and presentation path, then a GPUI renderer implementation integrated into the Windows window lifecycle (creation, resize, draw, recovery, atlas, GPU specs, and text/compositing behavior).

## Hardware relevance

The GeForce 9500 GT is an old GPU with advertised OpenGL 3.3 capability, so a legacy OpenGL route is worth a controlled experiment. That does not prove the current GPUI shaders, required GL extensions, context creation, or Windows presentation path will work on it.

## Previous OpenGL build and newer community work

The user already tested an unofficial Windows OpenGL community build and reported the same unsupported-GPU dialog. A separate Zed issue documents a Windows OpenGL build failing to initialize its graphics context on another legacy GPU. That report is not proof of the cause on this machine, but it warns that merely distributing an OpenGL-labelled executable is insufficient.

A community branch, `z3r0n3br4instorm/zed:gl33-backend`, was also found in 2026 and is described by its maintainer as an OpenGL 3.3-based version. It is a useful reference to inspect, but its GPUI layout is from a different codebase generation (`gpui_windows`, `gpui_wgpu`, and older platform crates), while this project uses `gpui_platform_windows` and a separate D3D11 renderer crate. It cannot safely be dropped into this pinned GPUI revision as a one-line dependency change. The next useful engineering step is a focused diff of its GL backend changes and a compatibility/porting assessment before attempting a merge.

## Proposed implementation sequence

1. Identify the exact GPUI revision and the renderer used by the previously tested community build.
2. Prototype a minimal Win32 OpenGL context and query the actual GL version/extensions on the target machine.
3. Confirm whether the 9500 GT driver returns a hardware OpenGL context rather than Microsoft's generic software implementation.
4. Port the required GPUI rendering primitives/shaders to the supported GL profile and wire it into `WindowGraphics`.
5. Add a Windows CI compile check, then produce a complete app package and test it on the actual target PC.
6. Compare editor interaction, scrolling, text rendering, and idle CPU usage against the WARP build.

## Acceptance criteria

- Startup log reports the NVIDIA GeForce 9500 GT and a hardware OpenGL renderer, not Microsoft Basic Render Driver or WARP.
- No unsupported-GPU dialog.
- Text, glyph atlases, transparency, window resize, and presentation work correctly.
- Performance is measured on the user's PC. A successful compile or CI run alone is not acceptance.

## Important limitation

The current codebase has no drop-in OpenGL Windows renderer. Implementing one is a substantial renderer/backend project, not a small configuration change. Do not replace the known-working WARP branch until the OpenGL path is independently validated.
