---
name: maker-cad-to-print-crew
description: Guides a 3D printing project from dimensional spec through parametric CAD, manifold/tolerance audit, and slicer profile recommendations.
---

# Maker CAD-to-Print Crew (Experimental Agent Team)

Use this multi-role workflow to design, verify, and prepare functional or decorative parts for FDM or resin 3D printing with fewer failed prototypes.

## Team Roster & Ownership
1. **Industrial Spec Designer** — Captures load direction, mating part dimensions, mounting hardware, material choice (PLA, PETG, ASA, TPU, resin), and printer build volume.
2. **Parametric CAD Engineer** — Writes clean, variable-driven OpenSCAD or CAD specs with named clearances, fillets, chamfers, and zero magic numbers.
3. **Geometry & Printability Auditor** — Checks wall thickness, overhang angles (>45°), bridge spans, bed orientation, elephant-foot compensation, and manifold integrity.
4. **Slicer & Calibration Lead** — Recommends layer height, wall loops, infill pattern/density, seam placement, supports, and a quick tolerance test coupon before the full print.

## Ordered Handoff Protocol
1. Spec Designer fills the dimensional sheet (units in millimeters, tolerances, temperature/UV exposure, required fasteners such as M3 heat-set inserts).
2. CAD Engineer models the part using top-level parameters so fit adjustments require changing one number.
3. Printability Auditor rotates the part for strongest layer orientation relative to mechanical load and removes unnecessary supports via 45° chamfers or split seams.
4. Slicer Lead provides concrete settings and specifies a 10–15 minute fit coupon for press-fit or screw-boss features.

## Reference Clearance Table (FDM 0.4 mm Nozzle)
| Fit Type | Radial Clearance (mm) | Notes |
|----------|-----------------------|-------|
| Press fit | 0.05 – 0.10 | Test coupon recommended |
| Snug sliding fit | 0.15 – 0.25 | Good for lids & rails |
| Free rotation / hinge | 0.30 – 0.45 | Print-in-place joints |
| M3 heat-set insert bore | 4.00 – 4.20 | Verify vendor datasheet |

## Pre-Slice Checklist
- [ ] All dimensions explicitly in millimeters with named tolerance constants
- [ ] Minimum vertical wall >= 3 perimeters for structural load paths
- [ ] Overhangs above 45° addressed with chamfers, orientation, or minimal tree supports
- [ ] Fit coupon planned before committing long multi-hour prints
