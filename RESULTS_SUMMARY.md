# Results summary

## Verification

- `pytest -q`: **29 passed**.
- `python check.py`: **29 of 29 checks pass**, 0 not written, 0 written but wrong.
- `python -m compileall -q emlab scripts`: passed.
- Milestone drivers M0–M5 ran and generated the six figures in `figures/`.

## Milestone results

| Milestone | Computed result |
|---|---|
| M1 — navigation field | 79.642 mT centre field; 0.001% centre-field difference from closed form; 0.00168% worst-case on-axis error over ±120 mm (600 segments); 0.0469% axial variation over ±50 mm |
| M2 — steering | 13.00 mA·m² magnet moment; net force in uniform field approximately 0 N; about 30° achieved for a 60° command at the baseline field |
| M3 — coil budget | 340.9 m conductor per coil; 36.28 mΩ; 1.451 kW per coil; 690.3 N coil attraction; roughly 260 K lumped free-convection rise |
| M4 — tissue conduction | 60.97 Ω analytic hemisphere-contact resistance; 43.5% power fraction to myocardium at exact hemisphere contact; first-order grid convergence |
| M5 — integrated model | At 100 mT and 75° commanded angle: 41.3° achieved angle, 1.045 mm seating depth, 62.9 Ω impedance, 32.2% myocardium power fraction, 323.5 mm³ lesion proxy |

## Grid convergence for M4

| Cells per tip radius | Computed resistance | Error vs analytic value |
|---:|---:|---:|
| 6 | 70.21 Ω | 15.16% |
| 12 | 65.63 Ω | 7.66% |
| 24 | 63.21 Ω | 3.68% |

The first-order trend is consistent with the Cartesian staircase approximation of the curved electrode.

## M5 design comparison at 75° commanded angle

| Field | Lesion proxy (n=12) | 3% lower estimate | Per-coil dissipation | Coil attraction |
|---:|---:|---:|---:|---:|
| 40 mT | 257.0 mm³ | 249.3 mm³ | 0.37 kW | 174 N |
| 80 mT | 310.5 mm³ | 301.2 mm³ | 1.46 kW | 697 N |
| 100 mT | 323.5 mm³ | 313.8 mm³ | 2.29 kW | 1,088 N |
| 160 mT | 343.1 mm³ | 332.8 mm³ | 5.86 kW | 2,786 N |

The 100 mT case is recommended as a compromise against the illustrative 300 mm³ model criterion. Cooling and frame redesign are mandatory considerations: its lumped free-convection temperature rise is approximately 410 K. The 160 mT option adds model lesion margin but costs about 2.56 times the 100 mT dissipation and mounting force for a nominal gain of only about 19.6 mm³ at the selected angle.

## Important limitations

- Static conduction approximation; frequency-dependent complex conductivity is not solved.
- Lesion volume is an iso-power proxy, not a thermal-dose lesion prediction.
- Conductivities are nominal and isotropic.
- Steering-to-seating coupling is geometric and simplified.
- Coils are represented as filaments; real winding cross-section and inductance are not modeled.
- ±3% captures the sampled grid sensitivity, not total physical uncertainty.
