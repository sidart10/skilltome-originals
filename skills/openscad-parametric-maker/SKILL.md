---
name: openscad-parametric-maker
description: Generates clean, variable-driven OpenSCAD models with explicit clearances, manifold-safe booleans, and FDM printability checklists.
---

# OpenSCAD Parametric Maker

Use this skill when designing enclosures, brackets, organizers, mounts, adapters, or replacement parts in OpenSCAD destined for 3D printing.

## Modeling Workflow
1. Capture exact physical dimensions in millimeters, mating hardware sizes (M2/M3/M4, bearings, magnets), load direction, and printer nozzle size.
2. Place every user-tunable dimension and clearance in a top-level `Parameters` block with zero magic numbers buried inside modules.
3. Add a small epsilon (`eps = 0.02;`) to every subtractive boolean cut so faces never z-fight or produce non-manifold shells.
4. Set `$fn` sensibly (`48`–`64` for curved functional parts, lower only during fast layout previews).
5. Design overhangs <= 45° and use chamfers on bed-facing edges to minimize elephant-foot binding.

## Starter Template
```scad
// Parametric project enclosure base (all units mm)
inner_w = 60;
inner_d = 40;
inner_h = 22;
wall = 2.4;       // 6 perimeters at 0.4 mm nozzle
clearance = 0.25; // snug lid fit
eps = 0.02;
$fn = 48;

difference() {
  cube([inner_w + wall * 2, inner_d + wall * 2, inner_h + wall]);
  translate([wall, wall, wall])
    cube([inner_w, inner_d, inner_h + eps]);
}
```

## Print-Ready Verification Checklist
- [ ] Every dimension and fit tolerance declared at the top of the file
- [ ] Subtractive cuts protrude past outer faces using `eps`
- [ ] Minimum load-bearing wall >= 3 nozzle perimeters (1.2 mm minimum for 0.4 mm nozzle)
- [ ] Lid/fastener clearances validated with a quick test coupon before full print
- [ ] Orientation chosen so tensile loads do not pull purely across layer lines
