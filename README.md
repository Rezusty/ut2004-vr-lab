# UT2004 VR Lab — Vertical Projection Fix

An independent contribution to [jmkokko's UT2004 VR](https://github.com/jmkokko/ut2004-vr), targeting version 0.1.2. This repository is not a replacement for the original mod.

## What it fixes

On the tested Meta Quest 3, the original mod exhibited apparent world deformation during head movement, particularly roll. Walls and corners appeared unstable even with one eye closed. A two-line correction to the vertical texture bounds in the Direct3D proxy resolved the observed issue.

**Validated on December 15, 2026:** SteamVR and Virtual Desktop XR (VDXR), including a fresh game installation. Other headsets and extended sessions have not been validated.

## Installation

First install Unreal Tournament 2004, the required OldUnreal 3374 x64 patch and the [original VR mod v0.1.2](https://github.com/jmkokko/ut2004-vr/releases/tag/v0.1.2). Confirm that the original mod launches. Close the game and back up the existing `System/d3d9.dll` and `System/openvr_api.dll` outside the game directory.

Download the corrected DLL from the [Releases](../../releases) section of this repository.

### SteamVR

1. Close the game.
2. Back up the original `System/d3d9.dll`.
3. Extract the corrected `d3d9.dll` into the game's `System` directory.
4. Keep the original Valve `openvr_api.dll`.
5. Launch the original `Play-VR.bat`.

### Virtual Desktop XR (VDXR)

The same corrected `d3d9.dll` is compatible with VDXR through OpenComposite.

1. Install the corrected `d3d9.dll` as described above.
2. Visit the [official OpenComposite repository](https://gitlab.com/znixian/OpenOVR).
3. Download the 64-bit per-game replacement `openvr_api.dll`.
4. Back up the original `System/openvr_api.dll`.
5. Copy the OpenComposite DLL into the game's `System` directory.
6. Select VDXR as the OpenXR runtime in Virtual Desktop Streamer.
7. Connect through Virtual Desktop and launch the original `Play-VR.bat` without starting SteamVR.

**Validated OpenComposite version:** 1.0.1539 x64.

**Validated source revision:** [`a27e7e6a64bdcd1eff6b7fba1ea2ea34bcf1273d`](https://gitlab.com/znixian/OpenOVR/-/tree/a27e7e6a64bdcd1eff6b7fba1ea2ea34bcf1273d).

Other OpenComposite versions have not been tested.

OpenComposite is a separate project and must be downloaded independently. It is not included in this release.

The replacement `openvr_api.dll` is OpenComposite: its name is intentional because the mod still calls OpenVR. This is not a native OpenXR port.

### Restoration

To switch back to SteamVR, restore the original Valve `openvr_api.dll` while retaining the corrected `d3d9.dll`.

To undo the fix entirely, restore both original DLLs.

## Developer resources

- [Technical report](TECHNICAL_REPORT.md): diagnosis, mathematical explanation, evidence and clean-install validation.
- [Minimal source patch](patches/vertical-projection-fix.patch): two-line change against upstream v0.1.2, verified with `git apply --check`.
- [Investigation summaries](docs/investigations/): English summaries of the five laboratory reports.

## Credits

Original UT2004 VR mod: **jmkokko**. OpenVR: Valve. OpenXR compatibility: the OpenComposite contributors. VDXR: Virtual Desktop. Investigation and corrective contribution: UT2004 VR Lab (Rezusty). All original project rights and license notices remain with their respective authors. No upstream endorsement is implied.
