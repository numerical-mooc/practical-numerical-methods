<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Module 3 modernization plan — Riding the wave

**Updated December 1, 2026.** The working architecture is three lessons on conservation laws and numerical methods, followed by the Sod shock-tube capstone. Lesson 11 is finished and in the book index. Lessons 12, 13, and the capstone below are proposed development work. The imported notebooks still have the old four-lesson numbering.

The module asks **what evidence makes a computed wave trustworthy?** Traffic gives learners two solutions they can predict on paper. First they use those solutions to judge where cars go. Then they use the same road and flux to investigate what a numerical method does near a discontinuity. Sod transfers those judgments to a system with several waves.

| Position | Investigation | Evidence the learner can interpret |
| --- | --- | --- |
| 11 · Conservation laws and traffic waves | Can an update conserve the number of cars and still put them in the wrong places? | Exact green-light fan, downstream vehicle count, and speed of the back of a red-light queue |
| 12 · Finite volumes and numerical fluxes | How well does a conservative method resolve the growing queue? | Exact shock position, cell-average error, and any overshoot beyond jam density |
| 13 · Limited reconstruction | Where does a slope help, and where should the scheme reduce it? | Hand-reconstructed face states, accuracy on a smooth wave, and resolution and bounds at the traffic shock |
| Capstone · Sod’s first test | Can a candidate Euler solver resolve the waves and maintain physical states? | Independently checked density, velocity, pressure, and wave locations at a specified time |

## Starting point in the current book

[Lesson 9](../book/modules/02-spacetime/09-1d-burgers.ipynb) already compares pointwise and conservative Burgers updates, checks the periodic mean, and distinguishes grid sensitivity from error against an exact solution. [Lesson 10](../book/modules/02-spacetime/10-traffic-flow.ipynb) already develops the quadratic traffic flux, plots speed and flux versus density, and tests a backward-flux update on an open road with positive characteristic speeds. Both include specification-driven numerical investigations. Module 3 can use those skills immediately. This division is recorded in [PNM-0006](../DECISIONS.md#pnm-0006-introduce-discrete-conservation-before-the-full-conservation-law-module).

### What Lesson 11 now establishes

- A fixed control volume gives the integral balance, the outward-flux signs, and the differential equation for smooth fields. The inviscid Burgers example motivates keeping the integral statement when a jump develops.
- In the green-light problem, density 10 meets an empty road at $x=2$. With $u_{\max}=1$, the edges of the rarefaction reach 1.5 and 2.5 at $t=0.5$. The characteristic diagram and exact density profile give students a reference they can construct themselves.
- The backward-flux update leaves that particular jump frozen. Both initial states have zero flux, so every numerical difference is zero. In the red-light problem, approach density 5 meets a stopped queue of density 10 at $x=3$. Counting cars gives the Rankine–Hugoniot speed $s=-0.5$ and the back of the queue reaches $x=2.4$ at $t=1.2$. The characteristic diagrams explain why one initial jump spreads and the other persists.
- Classical Lax–Friedrichs uses both neighbors and produces the spreading green-light profile, with visible numerical diffusion. The optional two-step stencil sketch explores why densities occur in pairs for these initial data. The executable static plots and paper sketches serve the current output-free book and classroom workflow.
- The closing activity delegates a matched-time downstream count on 80, 160, and 320 intervals. The learner predicts the exact count from the segment balance, specifies the measurement, audits the agent’s cells, and judges the result. Trapezoidal integration here estimates a physical observable from nodal samples. Lesson 12 will introduce a different discrete total when the unknowns become cell averages.

Use the [finished Lesson 11](../book/modules/03-wave/11-conservation-law.ipynb) as the source for notation, parameters, figures, and outcomes. Lesson 12 can begin with its final red-light prediction.

## Traffic material recovered from the legacy module

The [legacy module overview](https://github.com/numerical-mooc/numerical-mooc/tree/master/lessons/03_wave) identifies four traffic notebooks. The following choices are based on their initializers, update formulas, experiments, and closing challenges.

| Legacy source | What is worth carrying forward | Destination |
| --- | --- | --- |
| `03_01_conservationLaw.ipynb` | Its green-light initializer **ramps** up toward the light. The steepening ramp and eventual backward-stencil failure answer a different question from the frozen two-state example. Its separate excessive-CFL experiment illustrates how the speed bound changes with the model parameters. | Keep the ramp as an optional instructor demonstration. Use the actual wave-speed bound again when choosing the Lesson 12 step. Lessons 7, 9, and 10 already give students practice with CFL and steepening. |
| `03_02_convectionSchemes.ipynb` | The red-light comparison asks whether a smaller step improves classical Lax–Friedrichs and whether a sharper second-order profile has impossible densities. Its closing challenge varies the density of traffic arriving at the queue. | Retain the resolution question and one unlimited scheme in Lesson 12. Keep the incoming-density challenge as a short transfer exercise. The odd–even question is already in Lesson 11. MacCormack and reversing its predictor direction remain optional comparisons. |
| `03_03_aBetterModel.ipynb` | The quadratic model puts maximum flux at half jam density, where cars travel at half free-flow speed. The cubic asks whether another speed at capacity is compatible with the assumed speed–density curve. Changing the flux changes capacity, characteristic speeds, the CFL bound, and shock predictions. | Preserve the model question as an optional extension. The inherited choice of a positive root at a prescribed capacity speed of $0.7u_{\max}$ needs a physical branch audit before reuse. Check the density at the maximum, endpoints, monotonic vehicle speed, and the speed bound. Empirical claims require traffic data. The full SymPy exercise falls outside the three core lessons. |
| `03_04_MUSCL.ipynb` | Its strongest progression is from a physical cell to two states meeting at each face, then to reconstruction, one-sided slopes, minmod, and staged time integration. It invites learners to try an interface flux on the green-light problem as well as the red-light shock. | Move cell geometry, shared fluxes, and the local Riemann problem into Lesson 12. Reserve reconstruction and time integration for Lesson 13. Reuse the face and slope diagrams after checking their indexing against the new code. |

Two inexpensive questions deserve particular attention in authoring.

1. **How does the incoming density change the queue speed?** For the lesson’s flux $F(\rho)=\rho(1-\rho/10)$ and a stopped right state of 10, the jump balance simplifies to $s=-\rho_L/10$ for $0<\rho_L<10$. Changing the left state from 5 to 2.5 halves the upstream shock speed, even though disturbances on the approach now travel downstream. Ask for the sign and position on paper before changing one input in Lesson 12. This checks whether learners distinguish vehicle speed, characteristic speed, and shock speed.
2. **Does a smaller time step sharpen classical Lax–Friedrichs?** In the legacy comparison, the same step count at two Courant numbers also changes the final time. A short matched-time pilot at fixed spacing can isolate the effect. In classical LF the dissipation coefficient in the interface flux is $\Delta x/\Delta t$. Reducing the step also changes that coefficient. Keep this as an optional comparison if it adds evidence beyond the core shock plot.

## Lesson 12 — from the road balance to a shared interface flux

**Opening task.** Mark the known shock position at $t=1.2$ on a drawing of road cells. What density should a cell report if the back of the queue lies partway across it? Weight 5 and 10 by the lengths on either side of the shock. This introduces a cell average and supplies the exact comparison value for a cut cell. Choose fixed far-field data and a time before the waves reach the boundaries. Label the physical cells, faces, and any ghost cells explicitly.

**First reviewable chunk.** Integrate the conservation law over one cell and write the update with one numerical flux per face. Have students cancel the shared flux for a pair of adjacent cells on paper. Recover the classical LF update from its interface flux on a uniform grid. Then introduce piecewise-constant reconstruction and the two-state problem at a face. A useful check is the green-light face: the exact fan has density 5 there and physical flux 2.5, even though both initial states have zero physical flux.

**Second chunk.** Pilot a first-order Rusanov flux using a bound on $|F'|$ between the two adjacent states. Explain how this approximate flux differs from sampling the exact Godunov solution and from classical LF with coefficient $\Delta x/\Delta t$. Implement one unlimited comparison, the two-step Richtmyer form of Lax–Wendroff. Its half-step face prediction transfers directly to Sod. The legacy traffic notebook’s Jacobian-based Lax–Wendroff derivation and MacCormack predictor–corrector remain author references.

**Evidence and exit.** Compare the two core schemes at common physical times, spacing, initial cell averages, and boundary data. Overlay the exact shock, measure integrated absolute cell-average error, inspect extrema, and check cancellation against the boundary fluxes. Use a short refinement only where it helps distinguish a misplaced front from a broad or oscillatory transition. Students can delegate the comparison cells using their own exact reference and acceptance evidence. Their verdict should explain how a profile can get sharper while developing densities above 10. Pilot this contrast for the chosen grids and time steps before setting the exercise.

## Lesson 13 — reconstruction and limiting

Start from Lesson 12’s first-order face states. Ask what slope a learner would draw in a cell inside a ramp, at an extremum, and next to a jump. Show how the two reconstructed endpoints preserve the cell average. Develop minmod from the two one-sided slopes and follow one pair of face states into the same Rusanov flux. Introduce the two forward-Euler stages and averaging in SSP RK2, including when boundary data must be applied.

Hold the flux, time integrator, and step policy fixed when comparing piecewise-constant and limited-linear reconstruction. Use smooth periodic translation with an independent cell-average reference to measure accuracy. Return to the red-light shock to judge smearing, overshoot, and front position. Include intermediate-stage bounds and the stage-weighted boundary flux in the audit. A small agent task can extend a learner’s hand checks to a short grid sequence and report where the evidence supports the claim.

The prior import audit gives two reasons to pilot this lesson. The inherited MUSCL step at $\Delta x=\Delta t=0.04$ with densities $[0,0,0,5,7,7]$ and fixed endpoints 0 and 7 produced a negative density. The inherited MUSCL/RK2 red-light run also had larger integrated error than its LF/Euler comparison on the tested grids. Those observations concern the old implementation. Reproduce them before using them in class. Establish a sufficient time-step restriction for the actual reconstruction, flux, and stages, and check that the limiter preserves floating-point slopes. A successful shock plot alone cannot establish bounds preservation or smooth second-order accuracy.

## Capstone — Sod’s first shock-tube test

Carry the Richtmyer face predictor from Lesson 12 into the one-dimensional Euler system. The legacy assignment uses a tube on $[-10,10]$ m, a diaphragm at zero, $\gamma=1.4$, primitive states $(\rho,u,p)=(1,0,100000)$ and $(0.125,0,10000)$ in SI units, and $t=0.01$ s. Preserve those units when preparing the independent reference.

Introduce conserved density, momentum, and total energy per volume, the ideal-gas pressure recovery, the vector flux, and the wave speeds $u-c,u,u+c$. Ask learners to identify the rarefaction, contact, and shock in the reference. Specify what the candidate stores and match the comparison to that representation. Check pressure and density at intermediate and final states, balances of all three conserved quantities including boundary fluxes, and wave positions under refinement. Delegate a bounded review of the candidate solver. The final judgment and its independent evidence belong to the learner. A system MUSCL solver is an optional later extension. Align the assessed deliverable with the [capstone design](Assessment-and-Capstone-Design.md).

## Development order and review gates

1. **Pilot Lesson 12 on the red-light benchmark.** Establish grid geometry, exact cell averages, face and boundary signs, and matched-time runs. Review the opening derivation and one first-order step before adding Richtmyer and the comparison brief.
2. **Pilot Lesson 13 using the accepted Lesson 12 flux.** Verify reconstruction on hand-worked profiles and the stage update on a small array. Select smooth and discontinuous tests with distinct purposes. Review the limiter explanation and time-step assumptions before writing the comparison activity.
3. **Prepare Sod’s reference and candidate separately.** Verify units, wave locations, sampling, and tolerances before writing the learner brief. Check that a plausible defect can pass a visual inspection yet fail a specified physical or quantitative check.
4. **Integrate each finished chapter.** The imported files for convection schemes, the cubic model, and MUSCL are available as authoring sources. Resolve the old 13/14 filenames and any dependent links when the replacement chapters are ready. Publish them in the new order. No learner needs the cubic notebook to proceed to MUSCL. Keep numerical steps visible in each notebook, validate and execute it from a fresh kernel, clear outputs, and inspect a MyST build before adding the chapter to the book index.

Follow the [notebook-first architecture](Notebook-First-Code-Architecture.md) and the course’s [specification-driven delegation practice](../book/appendices/agent-use.md). The [Riemann book traffic chapter](https://faculty.washington.edu/rjl/riemann_book/Traffic_flow.html) serves as background reading for the wave patterns. Develop the course’s exposition, code, and characteristic plots independently. The original course notebooks remain the source for legacy exercises and attributed course figures.
