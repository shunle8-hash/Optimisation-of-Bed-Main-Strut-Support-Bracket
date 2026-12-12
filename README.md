# Optimisation of Bed Main Strut Support Bracket

Redesign of a failed bed-frame support bracket using static simulation and generative design, improving the factor of safety by **53%** and reducing peak stress by **61%**.

![Finalised bracket](media/24-finalised-bracket-render-1.png)

## Summary

The original bracket supporting a bed frame's main strut failed through delamination after extended use. This project re-analysed the real-world loads on the strut, then used **Autodesk Fusion 360 Generative Design** — validated by **SolidWorks static simulation** — to produce a stiffer, manufacturable replacement.

## Key Results

| Metric | Legacy Design | Finalised Design | Improvement |
|---|---|---|---|
| Factor of Safety | 2.38 | 3.65 | +53.36% |
| Von Mises Stress (MPa) | 92.4 | 35.91 | −61.14% |
| Max Displacement (mm) | 1.03 | 0.281 | −72.72% |

## Process

1. Load analysis of realistic bed usage conditions
2. Generative design (Fusion 360) to identify efficient load paths
3. Design-for-additive-manufacturing verification (wall thickness, overhangs, tolerances)
4. Simulation validation (SolidWorks)

## Tools

SolidWorks (CAD + static FEA) · Autodesk Fusion 360 (Generative Design)

## Full Report

See [`report/analysis.md`](report/analysis.md) for the complete load calculations, design iterations, and verification steps.
