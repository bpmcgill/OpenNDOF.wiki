# OpenNDOF Wiki

[OpenNDOF](https://github.com/bpmcgill/OpenNDOF) is an open-source Windows bridge for 3DConnexion 6-DOF input devices (SpacePilot, SpaceNavigator, SpaceExplorer, SpaceBall, Aerion). It reads raw HID reports directly – no proprietary driver required – and exposes them through:

- the **TDxInput COM API** (AutoCAD, SolidWorks, Solid Edge, Blender, Maya, …), and
- a **WPF dashboard** with per-app profiles and macros.

## Installation

Install with `OpenNDOF-Setup.exe` from the latest release. It installs the dashboard, **registers the TDxInput COM server automatically**, and unregisters on uninstall. The "Continuous build" pre-release always carries the newest fixes.

## Device/application support notes

- **Classic TDxInput COM API clients (older AutoCAD-family apps)** — supported.
  The COM server implements connection points itself so event-driven clients
  receive `SensorInput` / `KeyDown` / `KeyUp` at full device rate. Verify any
  install with:
  ```
  dotnet run --project tools\ComTestHarness -- 10
  ```
  (expect `RESULT: COM server healthy`; move the puck while it samples).
- **SolidWorks (tested 2016 and 2022)** — its 3Dconnexion support is **gated on
  the 3DxWare driver**: without it, SolidWorks never even loads the TDxInput COM
  server (verified via the activation trace). A COM replacement cannot serve
  SolidWorks; install 3DxWare for it (note 3DxWare only supports recent devices).
- **[[Fusion-360-SpaceMouse]]** — its built-in SpaceMouse support is tied to the 3DxWare driver and never uses the TDxInput COM API. An **experimental** add-in + bridge drives the Fusion viewport instead (see the page).
- **[[FreeCAD-3Dconnexion]]** — only works out of the box with recent hardware + the 3DxWare driver; older devices need a FreeCAD build compiled with raw-input support (see the page).

## Releases

- **Continuous build** — pre-release after every push to `master` (tag `ci-<run#>`, titled with its version, e.g. "Continuous build 1.0.0.9").
- **Official release** — create a `v*` tag: `git tag v1.0.0 && git push origin v1.0.0`.

## Other links

- Main README: <https://github.com/bpmcgill/OpenNDOF#readme>
- Issues: <https://github.com/bpmcgill/OpenNDOF/issues>
- Releases: <https://github.com/bpmcgill/OpenNDOF/releases>
