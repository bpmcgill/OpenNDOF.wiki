# Fusion 360 and the SpaceMouse — experimental add-in

**Short answer:** Fusion 360's *built-in* SpaceMouse feature cannot be enabled by
OpenNDOF — or by any COM server. Fusion uses the 3Dconnexion **3D Mouse SDK**,
which talks to the **3DxWare driver**; it never uses the TDxInput COM API that
OpenNDOF implements. No driver → Fusion's built-in SpaceMouse support is dead,
regardless of what else is installed.

## The experimental path: add-in + bridge

Because the driver-level path is closed, OpenNDOF ships an **experimental**
alternative that drives Fusion's viewport directly. It was proven by
[requies/Fusion360-Linux_Spacemouse](https://github.com/requies/Fusion360-Linux_Spacemouse)
(MIT) for Fusion under Wine; OpenNDOF ports the same pattern to Windows.

```
SpacePilot/SpaceExplorer
  → OpenNDOF HID read (tools\SpaceMouseBridge)
  → localhost UDP :39030
  → Fusion Python add-in (fusion\SpacenavBridge)
  → activeViewport.camera
```

### 1. Run the bridge

```powershell
dotnet run --project tools\SpaceMouseBridge
```

It connects to the device and forwards motion/button events to
`127.0.0.1:39030`. You should see `connected: SpacePilot (046D:C625)` (or your
device). Keep it running.

### 2. Install the add-in in Fusion

1. **Tools → Add-Ins … → Add** → select the `fusion/SpacenavBridge` folder.
2. Click **Run**. Enable "run on startup" if you want it always active.
3. Move the puck. Button 0 = fit view, button 1 = home.

### 3. Tuning

If motion feels too fast, slow, or reversed, edit the constants at the top of
`fusion/SpacenavBridge/SpacenavBridge.py` and restart the add-in:

```python
PAN_SCALE / ZOOM_SCALE / ROT_SCALE / ROLL_SCALE
PAN_X_SIGN / PAN_Y_SIGN / ZOOM_SIGN / PITCH_SIGN / YAW_SIGN / ROLL_SIGN
```

## Wire protocol (for other clients)

Plain ASCII over UDP, one datagram per event:

```
m <dx> <dy> <dz> <drx> <dry> <drz> 0\n    motion deltas (integer, raw units ~±350 full deflection)
b <pressed|0> <button>\n                   button press/release
```

## Known limits (read before relying on it)

- **Not driver-grade.** Navigation is applied to the viewport camera, not a
  driver-level input path; smoothness differs from the official driver.
- **Fusion API churn.** The add-in uses Fusion's Python API; a Fusion update can
  break or degrade it.
- **Fusion Electronics** uses the same `activeViewport` camera model, but its
  schematic editor has different camera semantics — expect the add-in to mainly
  help in the 3D modeling environment.
- The bridge and add-in are protocol-compatible with the Linux project named
  above, so tuning guidance there carries over.

## Honest alternatives

- **Install 3DxWare** for users who need Fusion's native SpaceMouse — note 3DxWare
  does not support some legacy devices (e.g., the original SpacePilot).
- **Skip Fusion** — COM-based apps (SolidWorks, AutoCAD, …) are fully supported.