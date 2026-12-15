# UT-VR-LAB-01 — Source code audit

English summary of the original French laboratory report, December 15, 2026. Not a full translation; raw logs and original report are retained separately.

Conditional GO. The audit traced OpenVR pose acquisition, UDP delivery, UnrealScript eye cameras, square ScriptedTexture rendering and D3D submission. Keyboard/mouse pitch could cause a head-relative transform if enabled; later configuration evidence excluded that path for the tested controller setup. Initial numerical crop identity reached 2.22e-16 but reused the same vertical convention, so it did not independently validate that convention. No fix was made.
