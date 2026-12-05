# Roblox Studio preset for Winlator (winlator-studio fork)

Fork of [brunodev85/winlator](https://github.com/brunodev85/winlator)
v11.2.0 (upstream `main` @ `30aafbdb9eea47b92669201621e03cd2cf04540d`),
LGPL-2.1. Package stays `com.winlator` for v0.1.

Scope of this fork: a **preset + packaging** project, not a native port.
Roblox Studio still runs as a Windows x86-64 binary under translation
(Box64 + Wine + DXVK). It cannot be turned into an Android APK.

Status: **v0.1 — docs + input profile + CI only, no code changes.**
Testable today with stock Winlator 11.2 — validate the preset before
any fork code exists (see v0.2 plan at the bottom).

## 1. Container settings (Redmi 9C first, Adreno in brackets)

| Setting | Value |
|---|---|
| Name | Roblox Studio |
| Screen size | **960×540** first (GPU headroom); 1280×720 only if stable [Adreno: 1280×720] |
| Windows version | Windows 10 |
| Wine version | bundled 10.10 (do not use a custom Wine build first) |
| WoW64 mode | ON |
| Vulkan driver | **Vortek 2.1** — Turnip is Adreno-only, useless on PowerVR [Adreno: Turnip 26.2.0] |
| OpenGL driver | **Gladio** first; Zink 2nd; VirGL 3rd [Adreno: Zink with Turnip] |
| DX wrapper (D3D) | **DXVK 1.10.3 first** — DXVK 2.x needs Vulkan 1.3; the Redmi 9C has Vulkan 1.1. WineD3D is the last resort [Adreno: DXVK 2.4.1] |
| DX wrapper (D3D12) | VKD3D 2.14.1 (default; Studio is D3D11, mostly irrelevant) |
| Audio driver | PulseAudio; if crackling, set latency to 90 ms |
| Box64 version | 0.4.4 (bundled) |
| **Box64 preset** | **Stability first** (`STRONGMEM=2 SAFEFLAGS=2 BIGBLOCK=0 X87DOUBLE=1`). Only move to Intermediate, then Performance, one step at a time, after a stable launch. Do NOT start on Performance. |
| Startup selection | Essential (15 Wine services off) |
| CPU list | all 8 cores; if thermal-throttling, pin to the 4× 2.3 GHz big cores |
| Show FPS | ON for test runs |
| Env vars | `WINEDEBUG=-all` (speed; remove when debugging). `DXVK_HUD=fps` for test runs only. Do NOT set `MESA_EXTENSION_MAX_YEAR=2003` for Studio. |
| Drives | D: → `/storage/emulated/0/Download` (installer + `.rbxl` export folder) |

Official Studio requirements for reference: Windows 10 1809+ 64-bit,
**3 GB RAM minimum / 8 GB recommended**, DirectX 10+ (DX11-class GPU
in practice), ~300 MB install / 10 GB free disk recommended,
4–8 Mbit/s internet, 2-button mouse + scroll wheel.

## 2. Components to install inside the container, in order

1. **Wine Mono** — Start Menu → System Tools → Installers
   (README tip for .NET needs).
2. **vcrun2019 + vcrun2022** — only if a missing-MSVCP/DLL error
   appears. The Studio installer normally bundles these.
3. **corefonts** — UI text rendering.
4. **WebView2 Evergreen Standalone Installer (x64)** — THE critical
   component. Download the official Microsoft standalone installer,
   run it inside the container, reboot the container. If login still
   fails: wipe/recreate the prefix and reinstall WebView2 before
   Studio (this is the Vinegar issue #466 pattern: Studio starts but
   cannot log in, "WebView2 installation required"). Winlator does
   NOT auto-install WebView2 — the preset must install it explicitly.
   Expect this to be the first hard gate.
5. **d3dcompiler_47** — shader compiler for the DXVK path.
6. Do NOT install dotnet48, directx9, or dgVoodoo unless a specific
   error names them. Studio is a native C++ app (not .NET Framework);
   Wine Mono covers its .NET-ish needs.

Winlator has no built-in Winetricks GUI in the upstream source mapped
for v11.2 — install the components above by running their official
installers inside the container. If no Winetricks entry point exists
in the fork, v0.2 must script manual installer runs.

## 3. Installer steps (official installer only)

1. Download `RobloxStudio.exe` ONLY from `create.roblox.com` /
   `roblox.com/install` (on a PC or in the Android browser).
   **Never from YouTube links or "Studio APK" sites** — phishing /
   account-stealer risk.
2. Copy it to the phone's `Download/` (mapped as D:).
3. In Winlator: create the container with §1, open it, run
   `D:\RobloxStudio.exe`. First run is slow (Box64 dynarec warm-up).
4. Let the installer finish and self-update. Needs ≥8 GB free
   storage (Studio + Wine prefix + Box64 cache grow fast).
5. Create a **shortcut** for Studio (not desktop double-click) so
   exec args, input profile and logs are per-shortcut.

## 4. Input profile

File: [`input_controls/Roblox Studio.icp`](../input_controls/Roblox%20Studio.icp)

Primary input: **physical mouse + keyboard via USB-OTG / Bluetooth.**
Touch alone cannot do reliable right-drag orbit or precise selection
in a desktop editor. Winlator touchscreen / virtual-mouse mode ON as
fallback.

Bindings in the profile: D-pad WASD, LMB select, RMB-drag orbit
camera, MMB-drag pan, wheel zoom (virtual mouse), Q/E fly down/up,
Shift fast-move (toggle), Ctrl (hold), Ctrl+S save, Ctrl+Z / Ctrl+Y
undo/redo, F5 Play Solo, Shift+F5 stop, Esc deselect. On-screen
buttons for RMB-drag, MMB, Ctrl, Shift, Esc, F5 (touch cannot chord
these reliably).

Notes:
- The `.icp` files in the repo root are Winlator's community profile
  library: import the file in the app (Input Controls → import).
  The APK's built-in profiles live in the `app` submodule assets
  (`controls-1..4.icp`); baking this profile into the APK is a v0.2
  item, not v0.1.
- Chord buttons (Ctrl+S, Ctrl+Z, Ctrl+Y, Shift+F5) are stored as
  multi-key bindings (`["KEY_CTRL","KEY_S","NONE","NONE"]`). Verify
  in-app that Winlator fires them as a chord; if it does not, use a
  physical keyboard for those actions.
- Test camera orbit at Gate 7 before anything else — pointer-lock is
  a known Wine failure point (Vinegar #950/#805/#263). Winlator runs
  in a virtual desktop, so orbit *may* work; do not assume it.

## 5. Test gates

See [`docs/ROBLOX-STUDIO-TESTLOG.md`](ROBLOX-STUDIO-TESTLOG.md).
In order — stop at the first red gate, change ONE variable:
G0 container desktop → G1 installer launches → G2 installer
completes → G3 splash → **G4 login via WebView2 (dummy account
ONLY)** → G5 editor UI → G6 3D viewport renders a baseplate →
G7 camera orbit/pan/zoom → G8 script editor + Play Solo →
G9 publish a test place from the dummy account.

## 6. Risks — Redmi 9C

Proof-of-concept only; daily use is not a realistic expectation.
Most likely outcome is failure at G4 (login/WebView2) or G6
(viewport) — both also fail on much stronger hardware.

Redmi 9C (Helio G35, 4 GB RAM, PowerVR GE8320, LineageOS 21 /
Android 14): 8× Cortex-A53, no native SSE4.1 (Box64 emulates it,
slower); **4 GB RAM vs 8 GB recommended**, plus ~1 GB Wine/Box64
overhead — expect OOM kills on large places; **PowerVR GE8320 =
Vulkan 1.1, OpenGL 3.2, DirectX 9_3, ~43.5 GFLOPS FP32** — DXVK 2.x
needs Vulkan 1.3, so only DXVK 1.10.3 / WineD3D is available;
**Turnip is Adreno-only and gives nothing on PowerVR**; no NTSync
(old kernel). A Snapdragon 8-series phone with 8–12 GB RAM is the
realistic test device if the 9C fails at G4/G6.

Studio self-updates on every launch: a green gate today can go red
tomorrow with no change on our side. Record the exact Studio version
that passed each gate.

Account safety: test ONLY with a dummy account. Never log the main
account into any unofficial build, and never download the installer
from a YouTube / third-party link.

## 7. Roadmap

- **v0.1 (this branch):** this preset doc, `Roblox Studio.icp`,
  test log, CI workflow (`.github/workflows/build.yml`) producing a
  debug APK. No app code changes.
- **v0.2 — minimal code diff (only if the preset looks viable):**
  1. `ContainerDetailFragment.java` in the `app` submodule — add a
     "Roblox Studio" container template filling §1 defaults.
     (Requires forking `brunodev85/winlator-app` first; the `app`
     submodule here still points upstream.)
  2. Box64 preset manager — add a `Studio` preset (= Stability values).
  3. Bake `Roblox Studio.icp` into the APK assets.
  4. README section on the fork + gates.
- **v0.3 — only if G4 passes:** automate WebView2 + VC++ install
  after prefix creation + auto-create the Studio shortcut. Do not
  start v0.3 before G4.

Build: GitHub Actions only (`.github/workflows/build.yml`),
`./gradlew assembleDebug` inside the `app` submodule directory.
No local Gradle builds. Release signing later with a NEW keystore
for this fork — do NOT reuse the DrxTool or Slauncher keystores.
