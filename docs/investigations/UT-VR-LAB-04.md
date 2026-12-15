# UT-VR-LAB-04 — OpenComposite and VDXR

English summary of the original French laboratory report, December 15, 2026. Not a full translation; raw logs and original report are retained separately.

GO for compatibility; NO-GO for runtime substitution alone. OpenComposite 1.0.1539 (a27e7e6a64bdcd1eff6b7fba1ea2ea34bcf1273d) ran the official mod through VDXR without SteamVR. Distortion persisted. Both runtimes reported vertical tangents -1.4281 and 0.9657. Inspection showed that index 2 represents angleDown and index 3 angleUp; texture V increases downward. The original crop is displaced by approximately 19.32% of its useful height. A two-line A/B test was proposed, not executed in this investigation.
