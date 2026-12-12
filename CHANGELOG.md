# SE-FRS changelog

## 1.6.4 — 2026-12-12

- Build the DX11 code into the plugin assembly instead of a separate `*.Dx11.dll`. Pulsar compiles one assembly per hub entry, so PluginHub installs never received the satellite; DX11 hub users now get the full DX11 path. The DX11 code is reached only by reflection after Anomaly commits DX11, so Vulkan sessions never load SharpDX or `VRage.Render11`.
- Declare `[assembly: SEVulkan.DualRenderer]` so SE-Vulkan accepts the plugin's DX11 references. Deploy removes a satellite left by an older build.
- Align the source (PluginHub) and MSBuild assembly versions with the release version.

## 1.6.3 — 2026-12-09

- Bundle the FidelityFX SDK 1.1.4 Vulkan runtime for Windows and Linux.
- Declare Anomaly owned-product demand (velocity, depth, Hi-Z, history, reactive mask) while enabled and release it on disposal, so Anomaly can skip producers nobody needs; older Anomaly hosts keep their existing behavior.

## 1.6.2 — 2026-10-23

- Share the game Graphics and plugin AA controller across renderers; Vulkan selections now apply native Off/FXAA settings and share the existing preview/cancel/commit behavior.
- Route Pulsar and Rich HUD AA controls through the same controller, including capability filtering and DLSS peer synchronization.
- Install Graphics UI hooks from the shared plugin and retain the device gate around the DX11 companion, including Pulsar's generated assembly identity.
- Disable the Vulkan FSR request and release the named upscale claim on disposal. Add both-runtime controller regressions and real game-method hook checks; visible in-game/vendor acceptance remains separate.

## 1.6.1 — 2026-10-14

- Update rendering/discovery regression coverage to require three settings controls and keep diagnostic buttons on the separate Status page.
- Rebind the DX11 companion to the live shared core in Pulsar source mode and reset assembly resolution on disposal.
- Serialize companion initialization, refuse device calls on pending/Vulkan routes, and retain readable missing-companion and invocation failures.
- Build and deploy matching Windows companions with isolated intermediates; remove unnecessary shared Publicizer access and preserve explicit device access grants.
- Add a dedicated renderer-neutral Status page, correct enum dropdown identity, and update initialization, acceptance, and rendering regressions for Legacy and Interim.

## 1.6.0 — previous release

Release 1.6.0 Vulkan FSR evaluate path

Version: 1.5.1 -> 1.6.0 (minor). DX11 stays on FSR 2.2.1.

Changelog:
- Move the DX11 FSR 2.2.1 device path into SpaceEngineersFRS.Dx11.dll.
- On Vulkan, ask the renderer to evaluate FSR 3.1.4 when amd_fidelityfx_vk.dll sits beside the plugin. FSR 4 is not used.
- Route the Anomaly host through RendererRoute. The temporal upscale remains the fallback when that library is absent.
- Keep the anti-aliasing handshake and quality dropdown on the shared plugin.

Co-authored-by: Cursor <cursoragent@cursor.com>
