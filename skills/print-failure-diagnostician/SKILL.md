---
name: print-failure-diagnostician
description: Diagnoses FDM and resin 3D printing defects systematically by visual symptom, material behavior, and single-variable calibration steps.
---

# Print Failure Diagnostician

Use this skill when troubleshooting warped corners, stringing, layer shifts, weak prints, elephant's foot, under-extrusion, clogged nozzles, or failed resin supports.

## Diagnostic Workflow
1. Identify the printer type (FDM Cartesian/CoreXY/delta or MSLA resin), material (PLA, PETG, ASA, ABS, TPU, standard/tough resin), nozzle size, and slicer preset.
2. Isolate the primary symptom from the first failing layer or height rather than guessing from the final tangled mess.
3. Rank the top 3 probable root causes from highest likelihood to lowest.
4. Recommend **one variable change per test print** so each run proves or eliminates a cause cleanly.
5. Verify environmental factors (wet filament, cold drafts, oily build plate, expired resin) before recommending hardware teardown.

## Quick Symptom-to-Fix Table (FDM)
| Symptom | Most Likely Cause | First Single Fix |
|---------|-------------------|------------------|
| First layer peeling / warping | Dirty bed, low Z-offset, drafts | Wash PEI plate with warm dish soap & water; lower Z by 0.02–0.05 mm |
| Fine wispy stringing | Wet filament or high nozzle temp | Dry spool (PLA 50°C / PETG 65°C for 4–6 hrs); drop temp 5°C |
| Gaps between walls & infill | Under-extrusion or low flow ratio | Run flow calibration pass (+3–5% test); check extruder tension |
| Sudden horizontal layer shift | Loose belt or snagging travel | Check belt tension and enable Z-hop over printed parts |
| Weak interlayer snapping | Too cool / excess cooling fan | Increase nozzle temp 5–10°C; reduce fan speed for PETG/ASA |

## Safety & Verification Checklist
- [ ] Never raise nozzle temperatures above hotend PTFE rating (~240–250°C non-all-metal)
- [ ] Ensure enclosure ventilation when printing ABS, ASA, or resin
- [ ] Change only one slicer or hardware setting per test coupon
- [ ] Record the winning setting as a named filament/material profile
