# FreeCAD and 3Dconnexion devices

**Plain answer first:** FreeCAD ≥ 1.0 ships with two possible 3Dconnexion
integrations, selected at **build time** via the CMake variable
`FREECAD_3DCONNEXION_SUPPORT`:

| Mode | Reads the device via | Driver required? | Hardware |
|---|---|---|---|
| `SDK` (default in official builds) | 3D Mouse SDK | **Yes – 3DxWare must be installed** | Recent devices only |
| `Raw Input` | Windows raw HID reports directly | **No** | **All devices**, including old SpacePilot / SpaceExplorer |

## Why an old SpacePilot shows nothing in official FreeCAD

Official Windows FreeCAD ≥ 1.0 builds are compiled in **SDK mode**. They talk to
the 3Dconnexion driver stack (3D Mouse SDK → 3DxWare), so without 3DxWare they
receive nothing. On top of that, SDK mode only supports **recent hardware** —
the 2006-era SpacePilot / SpaceExplorer are not covered.

FreeCAD's own documentation (3Dconnexion support page) says exactly this: old
devices require a self-compiled build with
`FREECAD_3DCONNEXION_SUPPORT="Raw Input"`.

## Making an old device work in FreeCAD

1. **Build FreeCAD with raw-input support**:
   ```bash
   cmake -DFREECAD_3DCONNEXION_SUPPORT=Raw Input <source-dir>
   ```
   (or set it through ccmake/cmake-gui). Build and run that build.
2. Plug the device in **before** starting FreeCAD (registration happens at startup).
3. **Keep the FreeCAD window focused** — FreeCAD's raw-input registration does
   not use `RIDEV_INPUTSINK`, so motion reports are only delivered while FreeCAD
   is the foreground application. Click inside the 3D view first.
4. Watch the **Report view** for:
   `Searching for 3Dconnexion device...` and `Found 3D mouse device ID {046D:C625}.`

## What FreeCAD's raw-input mode needs from the device

From FreeCAD's source (`src/Gui/3Dconnexion/GuiNativeEventWin32.cpp`):

- registers HID usage page `0x01`, usages `0x08 / 0x05 / 0x04`
  (multi-axis controller / gamepad / joystick),
- filters incoming devices to vendor IDs `0x046D` (Logitech) and `0x256F`
  (3Dconnexion),
- parses motion report `0x01` (x = byte 1, y = byte 3, z = byte 5),
  rotation report `0x02`, button report `0x03`.

These match the standard 3Dconnexion protocol, but note the **usage-page
matching**: if a legacy device does not expose one of the registered usages,
raw-input FreeCAD will not see it even when compiled in Raw Input mode.

## Does OpenNDOF interfere?

No. OpenNDOF reads the device through `<hid.dll>` with shared access
(`FileShare.ReadWrite`) and does not claim exclusive mode; several consumers
(FreeCAD raw input, OpenNDOF, the dashboard) can read the same device
simultaneously.

## Related

- [FreeCAD 3Dconnexion support wiki](https://wiki.freecad.org/3Dconnexion_input_devices)
- [[Fusion-360-SpaceMouse]] — a different integration story