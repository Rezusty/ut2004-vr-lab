# UT2004 VR v0.1.2 — Vertical Projection Bug

**Investigation, fix and validation | December 15, 2026 | Result: PASS on tested hardware**

## 1. Executive summary

The original UT2004 VR v0.1.2 produced persistent apparent geometric deformation on a Meta Quest 3, especially during head roll. The defect remained visible monocularly and under both SteamVR and OpenComposite/VDXR. Measurements showed that the square eye render targets had the expected projection and that the recorded eye cameras were synchronized. The remaining error was traced to the vertical texture bounds supplied to the compositor.

The fix changes two lines in `proxy/d3d9proxy.cpp`, function `SubmitFrame`, lines 1457–1458 of [upstream v0.1.2 (5484287abc077e5e01e8d168f6d90d9458a19d34)](https://github.com/jmkokko/ut2004-vr/blob/5484287abc077e5e01e8d168f6d90d9458a19d34/proxy/d3d9proxy.cpp#L1449-L1458).

```diff
- bounds.vMin = (1.0f + g_tan[e][2] / h) * 0.5f;
- bounds.vMax = (1.0f + g_tan[e][3] / h) * 0.5f;
+ bounds.vMin = (1.0f - g_tan[e][3] / h) * 0.5f;
+ bounds.vMax = (1.0f - g_tan[e][2] / h) * 0.5f;
```

No camera, engine, synchronization, shader or horizontal projection changes were introduced. The corrected proxy resolved the observed distortion in physical headset tests and in a subsequent clean installation.

## 2. Root cause

The mod renders a symmetric square image for each eye and selects an asymmetric subrectangle matching the runtime frustum. The vertical convention of `GetProjectionRaw` is easy to misinterpret: in the tested OpenComposite revision, output index 2 (`t`) is `tan(angleDown)` and index 3 (`b`) is `tan(angleUp)`. D3D texture V increases downward, whereas the physical vertical ray slope increases upward.

For `h = tan(FOV/2)` and an upward-positive slope `y`, the texture coordinate is `V(y) = (1 - y/h)/2`. Therefore the upper bound must be `V(b)` and the lower bound `V(t)`. The original calculation selects a vertically displaced rectangle. Its height remains correct, but its optical center is misplaced. A headset-relative offset can rotate with the head, explaining the apparent instability despite correct source focal lengths.

Using the recorded rounded tangents `t = -1.4281`, `b = 0.9657` and square FOV 110°:

| Quantity | Original | Corrected |
|---|---:|---:|
| vMin | 0.000017 | 0.161905 |
| vMax | 0.838095 | 0.999983 |
| Normalized height | 0.838078 | 0.838078 |
| Forward ray position from crop top | 59.66% | 40.34% |

The predicted displacement is 19.32% of the useful crop height, or 546.53 source pixels at 3376². These are calculated values, not measurements of the final optical image. The formulas coincide for symmetric vertical tangents (`b = -t`); this may explain why some configurations do not exhibit the issue, but no other headset was tested.

References: [Valve driver documentation](https://github.com/ValveSoftware/openvr/blob/master/docs/Driver_API_Documentation.md#ivrdisplaycomponent); [OpenComposite XrHMD.cpp, exact tested revision](https://gitlab.com/znixian/OpenOVR/-/blob/a27e7e6a64bdcd1eff6b7fba1ea2ea34bcf1273d/DrvOpenXR/XrHMD.cpp#L76-118).

## 3. Evidence leading to the fix

| Investigation | Key result |
|---|---|
| LAB-01 — Source audit | Identified projection, pose and runtime hypotheses. Initial algebra reused the same vertical convention on both sides and did not independently verify it. |
| LAB-02 — Projection | 28 square D3D views at 2608²; expected focal length 913.071 px; fitted fx 913.03 px and fy 913.30 px across 73 marker observations. Median radial error 0.53 px. The upstream ScriptedTexture/DrawPortal correction was effective in this tested configuration. |
| LAB-03 — Synchronization | 7,774 recorded pairs, including 7,714 gameplay pairs; 15,548 successful submissions. No systematic left/right or camera/proxy pose divergence found. On 7,090 analyzed on-foot pairs, angular error P95 0.01443°. The independent grid also produced a reported visual effect, but later proved to share the vertical convention error. Compositor mirror readback was black and inconclusive. |
| LAB-04 — Runtime isolation | Original mod reproduced the distortion through OpenComposite/VDXR with SteamVR absent. Source inspection established the vertical convention mismatch. |
| LAB-05 — Controlled correction | VDXR A/B comparison with matching configuration and UnrealScript package: original distorted, corrected stable. The same corrected proxy also passed SteamVR testing. |

The investigations progressively narrowed the problem rather than establishing every hypothesis as impossible. In particular, LAB-02 validates the source projection, not the final compositor output. LAB-03 does not establish absolute tracking accuracy or pixel freshness. The LAB-05 comparison used the distributed original binary versus a rebuilt corrected binary; compiler differences are possible, although the source change is limited to two lines.

## 4. Physical validation

LAB-05 used DM-Rankin without bots. The corrected build was reported stable during roll, yaw, pitch and translations, including monocular viewing, with no black borders or inversion and functional controllers. VDXR used 3376² targets; SteamVR used 2608². Both used 110° square FOV and render scale 0.85. Observations were made by the headset wearer, not by optical measurement.

### UT-VR-VAL-01 — Clean installation

| Step | Configuration | Observed result |
|---|---|---|
| 1 | Previous game installation removed; fresh UT2004 and OldUnreal patch installed | DM-Rankin launched without VR mod |
| 2 | Original VR mod v0.1.2 with SteamVR | Distortion immediately reproduced and present in DM-Rankin |
| 3 | SteamVR corrective ZIP installed | DM-Rankin stable; distortion no longer observed |
| 4 | VDXR corrective ZIP installed; Virtual Desktop without SteamVR | Same successful result |

This final test was reported by the tester on December 15, 2026. It verifies installation usability independently of the laboratory copies. No additional rollback/rechallenge, extended session or exhaustive controller test was reported for VAL-01.

### Environment

| Component | Version |
|---|---|
| PC | Windows 11 Pro; i7-11700K; RTX 5080 16 GB; 32 GB RAM |
| Headset | Meta Quest 3 |
| OldUnreal | 3374 (128.29), x64; `UT2004_v3374_[2026-10-20_19.13]_185bad7f` |
| Engine compilation | October 20, 2026, 21:13:01 |
| SteamVR | 2.19.7 x64, build v1796954977 (recorded startup log) |
| Virtual Desktop Streamer | 1.34.25 |
| Virtual Desktop Quest | 1.34.25 Beta — 210 |
| OpenComposite | 1.0.1539, revision `a27e7e6a64bdcd1eff6b7fba1ea2ea34bcf1273d` |

The engine build was confirmed in the clean-install game log. The SteamVR version comes from an earlier startup log on the same day, not a separately captured VAL-01 startup.

## 5. Reproduction and build provenance

Apply the two-line patch to upstream v0.1.2. The validated proxy was built with MSVC x64, `/O2 /MT`, C++17 and OpenVR 2.5.1. The original UnrealScript package is unchanged. The same corrected DLL is used for both packages.

SHA-256 of corrected `d3d9.dll`:

`d6c3f9e3a188f98180dc28705df9bd300ec9df7e9c50e751fb9ed42239c0fd35`

For a reproduction, launch the original mod on DM-Rankin, observe a fixed wall corner during moderate head roll, then repeat with the corrected proxy using the same runtime and settings. Compare monocular and binocular stability and check for clipping or inversion. Stop if uncomfortable.

## 6. Scope and attribution

The evidence supports the correction for the observed defect on the tested Quest 3. Other headsets, long sessions, unusual scenes and exhaustive input coverage remain untested. OpenComposite provides the OpenXR translation; this contribution does not implement native OpenXR. Public redistribution of the VDXR binary package requires a separate license and corresponding-source review.

Thanks to jmkokko for the original mod and its earlier projection work, and to Valve, OpenComposite and Virtual Desktop contributors. The five investigation summaries accompany this report; full original reports and raw evidence are retained separately in the private laboratory archive.
