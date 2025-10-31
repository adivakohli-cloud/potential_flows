POTENTIAL FLOWS VISUALISATION TOOL

A Python-based interactive project to plot streamlines and potential lines and map visual representations
of different kinds of elementary as well as superimposed flows.

OVERVIEW

This project provides a numerical and visual framework for analyzing and visualizing 2D potential flows
in fluid mechanics. It supports both elementary flow fields and superimposed flow configurations, 
allowing users to explore fundamental potential flow combinations such as:
*Uniform flow
*Source/Sink flow
*Vortex flow
*Doublet flow
*Superpositions: Rankine half-body, flow past cylinder, flow with circulation, etc.
The tool computes and plots streamlines and equipotential lines, and numerically identifies stagnation
points (where velocity = 0) using root-finding algorithms.

DEPENDENCIES

This script uses the following Python libraries:
*numpy
*scipy
*matplotlib
*sympy

CODE OVERVIEW

The script is organized into modular components for clarity and flexibility in visualizing 2D potential
flows.

Symbolic & Utility Setup:
Defines symbolic variables (x, y, U, kappa, Gamma, mu) using SymPy, computes r = √(x² + y²) and 
theta = atan2(y, x), and includes a helper _safe_r2() to avoid singularities near flow centers.

Elementary Flow Definitions:
Each function returns the velocity potential (phi), streamfunction (psi), and velocity components (u, v)
for the given field:

Uniform Flow:
phi = U(x cos α + y sin α), psi = U(y cos α − x sin α)

Source/Sink:
phi = (kappa / 2π) ln r, psi = (kappa / 2π) tan⁻¹((y − y₀)/(x − x₀))

Vortex:
phi = −(Gamma / 2π) tan⁻¹((y − y₀)/(x − x₀)), psi = (Gamma / 4π) ln(r²)

Doublet:
phi = −(mu / 2π) (x − x₀)/r², psi = −(mu / 2π) (y − y₀)/r²

Plotting Module:
plot_flow() uses Matplotlib to generate contour plots of streamlines (psi = constant) and equipotential 
lines(phi = constant) with equal aspect ratio for geometric accuracy.

Stagnation Point Detection:
find_stagnation() locates points where u = v = 0 using velocity magnitude minimization and root-finding
(scipy.optimize.root), ensuring convergence and uniqueness. Returns a list of stagnation coordinates.

Interactive Flow Composition:

Users can select between:
Mode 1: Single flow element (Uniform, Source/Sink, Vortex, Doublet).
Mode 2: Superpositions for classic configurations such as:
*Uniform + Doublet → Cylinder flow
*Uniform + Sink → Rankine half-body
*Uniform + Vortex → Rotating flow
*Uniform + Doublet + Vortex → Cylinder with circulation

The script outputs both numerical and analytical stagnation points after plotting.

CORE CONCEPTS ILLUSTRATED

*Superposition principle in potential flows
*Streamfunction–Potential relationship (orthogonal field representation)
*Velocity derivation from potential gradients
*Stagnation point computation via nonlinear root-finding
*Analytical vs numerical consistency

CONCLUSION
This project demonstrates analytical, numerical and visualisation aspects of 2D inviscid, irrotational
flows. It bridges theory with computation, and allows learners to better understand the visual aspects of
potential flows by plotting streamlines and potential lines, and computing stagnation points for different
kinds of elementary as well as superimposed flows. 
Author-Adiva Kohli 