# Roblox Studio — test log (Winlator fork)

Preset: [`docs/ROBLOX-STUDIO-PRESET.md`](ROBLOX-STUDIO-PRESET.md) ·
Input profile: `input_controls/Roblox Studio.icp` ·
Fork: `arbdevai/winlator-studio`, branch `studio-preset`.

Rules: run the gates in order. Stop at the first red gate and change
**ONE** variable at a time. Log the exact Studio version — Studio
self-updates on every launch, so a green gate today can go red
tomorrow. **Dummy Roblox account ONLY — never the main account.**

## Run template (copy per run)

- Date:
- Phone / SoC / RAM / GPU / Android:
- Winlator build (stock 11.2 / fork commit):
- Studio version (from splash / About):
- Container: screen / Vulkan driver / OpenGL driver / DX wrapper /
  Box64 preset / Wine version / env vars:
- Components installed in prefix (Wine Mono / WebView2 / vcrun / corefonts / d3dcompiler_47):

## Gates

| Gate | What must happen | Result (pass/fail + notes, exact error text) |
|---|---|---|
| G0 | Container creates, opens to Windows desktop | |
| G1 | `RobloxStudio.exe` installer launches (no instant crash) | |
| G2 | Installer completes, Studio files present in prefix | |
| G3 | Studio splash screen appears | |
| G4 | **Login via WebView2 (dummy account only)** — expected hardest gate | |
| G5 | Editor UI loads (Explorer / Properties / Toolbox visible) | |
| G6 | 3D viewport renders a baseplate (black screen → change DX wrapper first, then driver, then WineD3D, one at a time) | |
| G7 | Camera orbit / pan / zoom works (pointer lock) | |
| G8 | Script editor opens; Play Solo runs a baseplate | |
| G9 | Publish a test place from the dummy account | |

## Known failure patterns (from Vinegar / Wine)

- G4 "WebView2 installation required": reinstall WebView2 Evergreen
  Standalone (x64) inside the container; if still failing, wipe /
  recreate the prefix and install WebView2 before Studio.
- G4 browser-login fallback opens Chrome and cannot return to Studio:
  same fix as above — the in-app WebView2 login must work.
- G6 black viewport: DX wrapper first (DXVK 1.10.3 ↔ WineD3D on
  PowerVR), then OpenGL driver (Gladio ↔ Zink ↔ VirGL).
- G7 orbit broken: pointer-lock limitation — note whether virtual
  desktop + RMB-drag works or not; physical mouse required.
- "Exit status 53" / Studio won't open: corrupted prefix — reset
  prefix, reinstall.
- OOM kill on the Redmi 9C (4 GB RAM vs 8 GB recommended): use
  960×540, Essential startup, close all other apps, small test place.

## Runs

_No runs yet._
