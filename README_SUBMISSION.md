# Magnetically Steered Cardiac Ablation — Completed Course Project

**Course:** ECE — Electromagnetic Fields and Waves, Fall 2026  
**Prepared by:** Andrew Matthews  
**Instructor:** Soumitra R. Joy, Ph.D.

This package contains the implemented Python starter project, generated milestone figures, verification logs, and the written report deliverables.

## Contents

- `emlab/` — implementations for magnetostatics, catheter steering, coil thermal/mechanical budget, and tissue conduction.
- `tests/` — the supplied acceptance tests.
- `scripts/` — milestone drivers M0 through M5. Running them regenerates the figures in `figures/`.
- `figures/` — generated figures for the milestone report.
- `deliverables/` — the 9-page technical report and the 1-page design recommendation, each in DOCX and PDF format.
- `verification/` — final `pytest` and acceptance-check logs.
- `check.py` — the starter acceptance-check runner.
- `requirements.txt` — Python package requirements.
- The supplied course handouts and setup guides are retained at the project root.

## Run the project

Use Python 3.9 or newer, consistent with the supplied starter-kit setup guide. From this directory:

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
pytest -q
python check.py
```

Expected test result:

```text
29 passed
```

The M0 warm-up is an optional setup/learning exercise; the graded milestone drivers are M1–M5. Run an individual milestone driver with:

```bash
python scripts/m1_navigation_field.py
python scripts/m2_steering.py
python scripts/m3_coil_budget.py
python scripts/m4_tissue.py
python scripts/m5_system.py
```

Each script prints its computed values and writes its figure into `figures/`. Run `python scripts/m0_warmup.py` for the warm-up check.

## Main computed outcomes

- Helmholtz-pair centre field: **79.642 mT**; field variation along the axis over ±50 mm: **0.0469%**.
- Baseline field and shaft stiffness produce approximately **30°** achieved tip angle for a **60°** command.
- Baseline coil budget: approximately **1.451 kW per coil**, **2.90 kW total**, and **690 N** attractive force between coils.
- Hemisphere-contact electrode resistance: analytic value **60.97 Ω**; the finite-volume solution converges toward it under grid refinement.
- Integrated candidate at **100 mT** and a **75°** command: achieved tip angle **41.3°**, contact depth **1.045 mm**, impedance **62.9 Ω**, and lesion-volume proxy **323.5 mm³**.
- The 100 mT candidate's per-coil dissipation is approximately **2.29 kW**, coil attraction approximately **1.09 kN**, and lumped free-convection temperature-rise estimate approximately **410 K**. It therefore requires a redesigned cooling approach and structural support; it is not a viable uncooled design.

The recommendation uses **300 mm³ only as an illustrative model-comparison threshold**, not as a clinical lesion-size criterion. The stated ±3% lesion allowance represents the observed n=12 versus n=24 grid sensitivity in the steepest-angle comparison, not total biological or model uncertainty.

## Scope and interpretation

This is an educational electromagnetic simulation. The tissue model is a static conduction model; the reported lesion volume is an iso-power proxy rather than a bioheat/thermal-dose prediction. Conductivity values are nominal and isotropic, and the angle-to-contact relationship is a simplified geometric assumption. The reports discuss these limitations and distinguish computed model outputs from measured quantities (no physical measurements were performed).

The project is not a medical device design, clinical recommendation, or validated prediction of patient outcomes.
