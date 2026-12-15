# UT2004 VR Lab — Vertical Projection Fix

An independent contribution to [jmkokko's UT2004 VR](https://github.com/jmkokko/ut2004-vr), targeting version 0.1.2. This repository is not a replacement for the original mod.

## What it fixes

On the tested Meta Quest 3, the original mod exhibited apparent world deformation during head movement, particularly roll. Walls and corners appeared unstable even with one eye closed. A two-line correction to the vertical texture bounds in the Direct3D proxy resolved the observed issue.

**Validated on December 15, 2026:** SteamVR and Virtual Desktop XR (VDXR), including a fresh game installation. Other headsets and extended sessions have not been validated.

## Installation

First install Unreal Tournament 2004, the required OldUnreal 3374 x64 patch and the [original VR mod v0.1.2](https://github.com/jmkokko/ut2004-vr/releases/tag/v0.1.2). Confirm that the original mod launches. Close the game and back up the existing `System/d3d9.dll` and `System/openvr_api.dll` outside the game directory.

| Package | Files to replace | Runtime |
|---|---|---|
| `UT2004VR-v0.1.2-SteamVR-Fix.zip` | `d3d9.dll` | SteamVR; retain the original Valve OpenVR DLL |
| `UT2004VR-v0.1.2-VDXR-Fix.zip` | `d3d9.dll`, `openvr_api.dll` | Virtual Desktop with VDXR selected |

Extract the indicated DLLs into the game's `System` directory and launch the original `Play-VR.bat`. For VDXR, connect through Virtual Desktop and leave SteamVR closed. The replacement `openvr_api.dll` is OpenComposite: its name is intentional because the mod still calls OpenVR. This is not a native OpenXR port.

To switch back to SteamVR, restore the original Valve `openvr_api.dll` while retaining the corrected `d3d9.dll`. To undo the fix entirely, restore both original DLLs.

The packages have been tested locally. Public binary distribution is pending licensing review; this documentation does not imply that GitHub release assets are already available.

## Developer resources

- [Technical report](TECHNICAL_REPORT.md): diagnosis, mathematical explanation, evidence and clean-install validation.
- [Minimal source patch](patches/vertical-projection-fix.patch): two-line change against upstream v0.1.2. The reconstructed patch uses zero context and has not been checked against the upstream checkout here; verify indentation and apply with `git apply --unidiff-zero --check` followed by `git apply --unidiff-zero` from the upstream source root.
- [Investigation summaries](docs/investigations/): English summaries of the five laboratory reports.

## Credits

Original UT2004 VR mod: **jmkokko**. OpenVR: Valve. OpenXR compatibility: the OpenComposite contributors. VDXR: Virtual Desktop. Investigation and corrective contribution: UT2004 VR Lab (Rezusty). All original project rights and license notices remain with their respective authors. No upstream endorsement is implied.
