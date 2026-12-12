# Optimisation of Bed Main Strut Support Bracket — Full Report

## Project Overview

This project documents the design and development of an improved, optimised structural bracket for the main strut of a bed frame. The goal was to analyse the loads acting on the strut under real-world conditions, then use those insights — together with generative AI design tools — to produce a bracket with better load transfer and structural stiffness.

**Software used:**
- **SolidWorks** — CAD modelling (component & assembly) and static force simulation
- **Autodesk Fusion 360** — Generative design for bracket optimisation

## Background

Below is the bed frame assembly being analysed.

<table>
  <tr>
    <td><img src="../media/01-bed-assembly-overview.jpg" width="100%"></td>
    <td><img src="../media/02-bed-assembly-detail.jpg" width="100%"></td>
  </tr>
</table>

Due to the failure of the support pin at the base of the main strut, the strut is no longer adequately restrained against rotation about the axis of the beam support above it. As a result, when a sudden load is applied to either side of the bed, the main strut rotates, leading to a loss of structural stability and noticeable sagging in the middle of the bed.

![Strut rotation failure illustration](../media/03-strut-rotation-failure.gif)

An earlier iteration of the bracket was designed and fabricated using additive manufacturing. However, after extended periods of use, the component exhibited signs of delamination, indicating that the initial design was insufficient to withstand the loads imposed on the main strut reliably.

![Delaminated legacy bracket](../media/04-delaminated-legacy-bracket.png)

This forms the basis for the need for a new structural bracket design — one capable of resisting the applied loads while being structurally optimised.

## Obtaining the Optimised Design

The finalised optimised bracket design was achieved through the following sequence of steps:

1. **Load Analysis** – Identify the forces and constraints acting on the main strut based on realistic usage conditions
2. **Design Optimisation** – Develop a structurally efficient bracket using insights from load analysis, aided by Generative AI
3. **Design Verification** – Evaluate the proposed design against mechanical requirements and practical constraints to ensure feasibility when fabricating the bracket
4. **Simulation Verification** – Use computational simulation to validate structural performance and confirm the bracket resists applied loads and deformation within the specified factor of safety

## Load Analysis

Below is an illustration of a realistic usage condition under which the main strut will be placed.

![Load case illustration](../media/05-load-case-illustration.png)

**Assumptions made:**

1. **Loading**
    1. The bed frame is subjected to normal use (no sudden impacts or abrupt movements)
    2. Only static loads are analysed
    3. Compressive load experienced by the main strut is a point load acting at the centre of the support beam
    4. A safety factor of 2 is used
    5. Only one person is lying on either side of the bed at any one time (500 mm away from the main strut)
2. **Material**
    1. Material used for simulation of the bracket designs: Nylon 12
    2. The bed frame is made of pine wood
    3. The bed is assumed to be made of a uniform material
    4. Components making up the bed frame are homogeneous (consistent mechanical properties)

Considering these, the breakdown of the magnitude and position of the loads acting on the main strut is as follows:

| Load Contributor | Load Applied | Magnitude |
|---|---|---|
| Human | Weight (eccentric compressive load) | 90 × 9.81 = 883 N |
| Human | Bending moment (lying on either side of main strut) | 900 × 0.5 = 450 Nm |
| Human | Force due to bending moment | (450 × 0.25 × 12)/(0.05²) = 0.54 × 10⁶ N |
| Bed | Weight (compressive load) | 70 × 9.81 = 687 N |
| Base Board | Weight (compressive load) | 1.5 × 1.8 × 0.03 × 350 = 278 N |

![CAD model with loads applied](../media/06-cad-model-loads-applied.png)

**Constraints considered:**
1. Fixed Geometry
2. Slider/Roller

After establishing the loadings and constraints involved, they were transferred to the CAD model of the legacy bracket (initial iteration).

| Legend | Definition | Remarks |
|---|---|---|
| Blue Arrows | Loads applied | NIL |
| Green Regions (Preserve Geometry) | Incorporates bodies into the final design; does not change during generation of the outcome | Geometries where loads and constraints are applied |
| Red Regions (Obstacle Geometry) | Empty space where material is not placed during generation of the outcome | Represents the main strut |
| Yellow Regions (Starting Shape) | Initial body from which generation of the outcome starts | Initial design of bracket |

<table>
  <tr>
    <td><img src="../media/07-generative-design-setup-1.png" width="100%"></td>
    <td><img src="../media/08-generative-design-setup-2.png" width="100%"></td>
  </tr>
</table>

## Design Optimisation

By applying the specified loadings along with the defined geometric and structural constraints, the "Generative Design" feature in Autodesk Fusion 360 was employed to produce the first iteration of the optimised support bracket.

![Generative design output](../media/09-generative-design-output.png)

**Specification of optimised bracket (first iteration):**

| Metric | Value |
|---|---|
| Volume (mm³) | 43,116.965 |
| Mass (kg) | 0.044 |
| Max Von Mises Stress (MPa) | 90.086 |
| Max Displacement (mm) | 1.070 |
| Minimum Factor of Safety | 2.442 |

<table>
  <tr>
    <td align="center"><b>Generative Design Process</b></td>
    <td align="center"><b>Fusion Displacement</b></td>
  </tr>
  <tr>
    <td><img src="../media/10-generative-design-animation.gif" width="100%"></td>
    <td><img src="../media/11-fusion-displacement-simulation.gif" width="100%"></td>
  </tr>
</table>

Since this design was produced to satisfy specified loads and constraints using the Generative Design feature, the resulting geometry exhibits organic-looking and complex shapes. Although these shapes are optimised for strength, material efficiency and factor of safety, they present practical challenges when fabricating using additive manufacturing. Features such as thin walls, overhangs requiring supports, and regions with inaccessible areas make fabrication difficult or impossible without modification.

## Design Verification

The optimised design created through generative design was checked for the following parameters:

1. Design for Additive Manufacturing
    1. Presence of thin features (small diameters & thin walls)
    2. Overhangs that require supports
2. Addition of features to enhance the design
3. Inclusion of tolerances to ensure proper fitting of the part when installed

### Presence of Thin Features

The wall thickness of the bracket generated by Fusion was increased from 1 mm to 4 mm to improve structural rigidity. In addition, the intersecting wall edges were joined and filleted to strengthen these regions and reduce stress concentration under loading.

![Wall thickness comparison](../media/12-wall-thickness-comparison.png)

The cross-sections of the connections supporting the main strut were checked to ensure that all critical diameters exceeded 3 mm. Given the anisotropic nature of additively manufactured components, features with dimensions below this threshold would exhibit reduced strength along certain loading directions, compromising structural reliability.

![Cross-section check](../media/13-cross-section-check.png)

### Overhangs That Require Supports

Organic features with overhang angles exceeding 45° were redesigned into prismatic geometries with controlled overhang angles of 45°. This modification reduces the need for support structures during fabrication, which in turn minimises material usage and shortens print time.

![Overhang redesign](../media/14-overhang-redesign.png)

### Addition of Features to Enhance the Design

An additional strut (∅3 mm) was added to connect the base of the component to the joint supporting the main strut. This structural reinforcement reduces overall deflection and helps redistribute stresses away from the joint edge.

![Reinforcing strut added](../media/15-reinforcing-strut-added.png)

Chamfers were added to minimise the occurrence of elephant's foot during additive manufacturing and to eliminate sharp edges. Fillets were incorporated to reduce stress concentrations and further remove sharp edges.

<table>
  <tr>
    <td><img src="../media/16-chamfers-fillets-1.png" width="100%"></td>
    <td><img src="../media/17-chamfers-fillets-2.png" width="100%"></td>
  </tr>
</table>

### Inclusion of Tolerances to Ensure Proper Fitting

An offset of 0.2 mm was applied on the walls in contact with the main strut (50 mm → 50.4 mm) to account for machine tolerances and also a transition fit.

![Tolerance offset on main strut](../media/18-tolerance-offset-main-strut.png)

A radial offset of 0.05 mm was applied to the pin slots to achieve a tighter fit for the support pin. This reduces relative movement during loading.

<table>
  <tr>
    <td><img src="../media/19-pin-slot-tolerance-1.png" width="100%"></td>
    <td><img src="../media/20-pin-slot-tolerance-2.png" width="100%"></td>
  </tr>
</table>

## Simulation Verification

The edited version of the optimised design was simulated under the same loading conditions and constraints to verify whether the changes affected the overall structural integrity of the part.

| Legend | Description |
|---|---|
| Brown Arrows | Fixed constraints |
| Green Arrows | Slider/roller constraints |
| Magenta Arrows | Loads |

![Simulation verification setup](../media/21-simulation-verification-setup.png)

Results of the simulation are shown below.

<table>
  <tr>
    <td align="center"><b>Von Mises Stress</b></td>
    <td align="center"><b>Displacement</b></td>
  </tr>
  <tr>
    <td><img src="../media/22-solidworks-stress-simulation.gif" width="100%"></td>
    <td><img src="../media/23-solidworks-displacement-simulation.gif" width="100%"></td>
  </tr>
</table>

By increasing the wall thickness of the optimised design and anchoring two angled cylindrical struts from the base of the component to the lower connection point, both the overall Von Mises stress and maximum displacement were reduced, while the safety factor increased. The differences in structural performance between the iterations are summarised below.

| Criteria | Optimised Design | Finalised Optimised Design | % Change |
|---|---|---|---|
| Factor of Safety | 2.44 | 3.65 | +49.59% |
| Von Mises Stress (MPa) | 90.08 | 35.91 | −60.13% |
| Max Displacement (mm) | 1.07 | 0.281 | −73.74% |

## Finalised Optimised Bracket

<table>
  <tr>
    <td><img src="../media/24-finalised-bracket-render-1.png" width="100%"></td>
    <td><img src="../media/25-finalised-bracket-render-2.png" width="100%"></td>
    <td><img src="../media/26-finalised-bracket-render-3.png" width="100%"></td>
  </tr>
</table>

Comparison of specifications between the three designs:

<table>
  <tr>
    <td align="center"><b>Legacy Design</b></td>
    <td align="center"><b>Optimised Design</b></td>
    <td align="center"><b>Finalised Optimised Design</b></td>
  </tr>
  <tr>
    <td><img src="../media/27-comparison-legacy-design.png" width="100%"></td>
    <td><img src="../media/28-comparison-optimised-design.png" width="100%"></td>
    <td><img src="../media/29-comparison-finalised-design.png" width="100%"></td>
  </tr>
</table>

| Criteria | Legacy Design | Optimised Design | Finalised Optimised Design |
|---|---|---|---|
| Factor of Safety | 2.38 | 2.44 | 3.65 |
| Von Mises Stress (MPa) | 92.4 | 90.08 | 35.91 |
| Max Displacement (mm) | 1.03 | 1.07 | 0.281 |

## Conclusion

This project demonstrated how engineering problems rarely have single-step solutions. Initial simulations validated the shortcomings of the legacy bracket. Generative design was used not as a final solution, but as an exploratory tool to identify efficient load paths and structural inefficiencies. Through interpretation and analysis of simulation results, as well as consideration of fabrication limitations, improvements were made during the design verification phase to achieve a support bracket that is not only structurally stiff and optimised but also manufacturable.
