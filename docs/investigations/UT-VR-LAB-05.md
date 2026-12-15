# UT-VR-LAB-05 — Vertical projection correction

English summary of the original French laboratory report, December 15, 2026. Not a full translation; raw logs and original report are retained separately.

GO under VDXR and SteamVR. The two vertical bounds were corrected in SubmitFrame. The VDXR A/B test retained matching INI files and UnrealScript package. Original distortion was reproduced; corrected geometry was reported stable, including monocular viewing, with no black borders or inversion and functional controllers. The same corrected proxy passed SteamVR. The predicted shift at 3376² is 546.53 pixels. Tests were short, on Quest 3 in DM-Rankin without bots. The original binary and rebuilt corrected binary may differ in compiler provenance. See the main technical report for the exact change and clean-install follow-up.
