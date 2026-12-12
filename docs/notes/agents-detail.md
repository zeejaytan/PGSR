# AGENTS.md detail: moved text
Moved verbatim from AGENTS.md on 2026-12-13 to shorten what every session loads (pr-workspace .scratch/token-usage). AGENTS.md keeps the rule and points here.

## Fork changes against upstream

1. ~~**`render.py` — fuse through camera-to-world, not its inverse.**~~ WITHDRAWN 2026-09-13 (was wrong; upstream pass-through is correct — see below). Do not re-add without a fusion-location check against the training points.
   - The 2026-09-11 invert (`pose = np.linalg.inv(pose)`, "Open3D takes camera-to-world") was built on an untested assumption: `scripts/probe_fusion_pose.py` only shows pose ≠ inv(pose), never which one the integrator wants. Fused with the invert, variant A lands ~5 units from its own training points ([-0.60,1.19,4.28]..); fused stock, it sits on them ([-0.74,-0.33,-0.44].. vs points [-1.01,-0.31,-0.42]..), same model/depths/masks. Upstream's 0.47 DTU chamfer with W2C passed straight through was the evidence all along. Decisive probes: `scripts/probe_depth_hist.py` (depths acquitted), `scripts/probe_backproject.py` (projection ≠ integration convention).
