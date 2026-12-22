# GPUI WARP fallback: implementation design

## Scope

This is the next implementation task for the legacy-GPU branch. The WARP smoke test on the target Windows 10 machine passed: `D3D11CreateDevice` with `D3D_DRIVER_TYPE_WARP` returned `S_OK` and feature level `11_0`.

This document is an implementation design, not a claim that the renderer has been modified or built.

## Why the Zed repository alone is insufficient

The Zed workspace pins all GPUI crates to the external repository `zed-industries/gpui` at commit:

`ae352876787d0f3ec39592b7ba8fc6186eb4700e`

The relevant code is therefore outside this repository:

- `crates/gpui_platform_windows/Cargo.toml`
- `crates/gpui_renderer_d3d11/src/directx_devices.rs`

A real code change must be made in a GPUI fork (or upstream GPUI) and then the Zed workspace dependencies must be pointed at that exact GPUI commit. Editing only Zed's startup code or changing the feature-level list is not sufficient.

## Current behavior at the pinned GPUI revision

`DirectXDevices::new()` calls `get_adapter()`. That function enumerates DXGI adapters and calls `D3D11CreateDevice` with:

- the enumerated adapter,
- `D3D_DRIVER_TYPE_UNKNOWN`,
- feature levels 11.1, 11.0, and 10.1.

The resulting device is rejected unless `D3D11_FEATURE_D3D10_X_HARDWARE_OPTIONS` reports support for `ComputeShaders_Plus_RawAndStructuredBuffers_Via_Shader_4_x`.

The WARP test used a different creation path: a null adapter and `D3D_DRIVER_TYPE_WARP`. A successful explicit WARP test does not prove that the current DXGI hardware-adapter enumeration will select WARP automatically.

## Proposed GPUI change

Implement an explicit fallback in `directx_devices.rs`:

1. Keep the existing hardware-adapter path unchanged and prefer it whenever it passes all existing capability checks.
2. Make adapter enumeration terminate cleanly on DXGI's end-of-enumeration result instead of relying on an unconditional loop.
3. If no hardware adapter passes the existing checks, attempt WARP explicitly with `D3D11CreateDevice`, a null adapter, and `D3D_DRIVER_TYPE_WARP`. Request feature level 11.0 first (the target machine's smoke test confirmed this level).
4. Run the same `CheckFeatureSupport(D3D11_FEATURE_D3D10_X_HARDWARE_OPTIONS)` structured-buffer capability check on the WARP device. Do not assume the smoke test covered this optional capability.
5. Obtain the DXGI adapter associated with the created WARP device through the device's `IDXGIDevice` interface and `GetAdapter()`, then store it in `DirectXDevices`. This is important because later presentation/swap-chain code needs the adapter associated with the device.
6. Log an unambiguous renderer choice such as `Using Microsoft WARP software renderer`, and preserve the original hardware-adapter error if both paths fail.
7. Do not make WARP the default on supported GPUs. It is a fallback only.

## Tests required before shipping

- Unit/integration coverage for hardware success, hardware failure followed by WARP success, and both paths failing.
- Build the GPUI Windows crates and then Zed for `x86_64-pc-windows-msvc`.
- On the target PC, verify startup, window resize, minimize/restore, display scaling, text rendering, scrolling, and shutdown.
- Benchmark idle CPU, typing latency, scroll smoothness, and opening a representative project against VS Code on the same machine.
- Check for device-lost/recovery behavior and ensure the WARP path does not accidentally select the GeForce 9500 GT.

## Performance expectation

The target CPU is a Pentium Dual-Core E5700. WARP is a CPU software rasterizer; a successful device creation is only a compatibility result, not a performance result. The target may be able to edit text comfortably but still struggle with continuous repainting, large windows, or complex UI. The only valid way to judge whether it meets the user's VS Code target is a real build and side-by-side measurement on that PC.

## Current status

- [x] WARP D3D11 device-creation smoke test on the target PC: passed at feature level 11.0.
- [x] Located the exact GPUI source and Zed dependency pin.
- [ ] Create/maintain a GPUI fork with the explicit fallback.
- [ ] Point this Zed branch at the tested GPUI commit.
- [ ] Build Windows binary.
- [ ] Run and benchmark on target hardware.

No production renderer code has been changed in this commit.