# Optimisation of Bed Main Strut Support Bracket

Redesign of a failed bed-frame support bracket using static simulation and generative design, improving structural safety factor by **50%** and reducing stress by **60%**.

## Summary

The original bracket supporting a bed frame's main strut failed after fatigue-related delamination. This project re-analysed simplified real-world loads on the strut, then used **Autodesk Fusion 360's Generative Design** — guided by a **SolidWorks static simulation** — to produce a stronger, lighter, manufacturable replacement.

## Key Results

| Metric | Legacy Design | Finalised Design | Improvement |
|---|---|---|---|
| Factor of Safety | 2.38 | 3.65 | +53% |
| Von Mises Stress (MPa) | 92.4 | 35.91 | −61% |
| Max Displacement (mm) | 1.03 | 0.281 | −73% |

## Process

1. Load analysis of real-world bed usage conditions
2. Generative design (Fusion 360) to explore optimal load paths
3. Design-for-manufacturing verification (wall thickness, overhangs, tolerances)
4. Final simulation validation (SolidWorks)

## Tools

SolidWorks (CAD + static FEA) · Autodesk Fusion 360 (Generative Design)

## Full Report

See [`report/analysis.md`](report/analysis.md) for the complete load calculations, design iterations, and verification steps.
```
