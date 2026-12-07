<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Module 3 modernization plan — Riding the wave

**Updated December 7, 2026.** Lessons 11 and 12 are in the book. Lesson 13 is in development, followed by Sod’s first shock-tube test. With two classes for the end of the module, use the first for the red-light comparison in Lesson 12. Open the second with reconstruction and minmod, demonstrate the worked traffic experiment, and reserve most of the meeting for starting Sod together. Students can carry out the controlled limiter comparison independently.

The module asks **what evidence makes a computed wave trustworthy?** Traffic gives learners two solutions they can predict on paper. First they use those solutions to judge where cars go. Then they use the same road and flux to investigate what a numerical method does near a discontinuity. Sod transfers those judgments to a system with several waves.

| Position | Investigation | Evidence the learner can interpret |
| --- | --- | --- |
| 11 · Conservation laws and traffic waves | Can an update conserve the number of cars and still put them in the wrong places? | Exact green-light fan, downstream vehicle count, and speed of the back of a red-light queue |
| 12 · Finite volumes and numerical fluxes | How well does a conservative method resolve the growing queue? | Exact shock position, cell-average error, and any overshoot beyond jam density |
| 13 · Limited reconstruction | Where does a slope help, and where should the scheme reduce it? | Hand-reconstructed face states, then shock resolution and density bounds with three choices of slope |
| Capstone · Sod’s first test | Can a candidate Euler solver resolve the waves and maintain physical states? | Independently checked density, velocity, pressure, and wave locations at a specified time |

## Starting point in the current book

[Lesson 9](../book/modules/02-spacetime/09-1d-burgers.ipynb) already compares pointwise and conservative Burgers updates, checks the periodic mean, and distinguishes grid sensitivity from error against an exact solution. [Lesson 10](../book/modules/02-spacetime/10-traffic-flow.ipynb) already develops the quadratic traffic flux, plots speed and flux versus density, and tests a backward-flux update on an open road with positive characteristic speeds. Both include specification-driven numerical investigations. Module 3 can use those skills immediately. This division is recorded in [PNM-0006](../DECISIONS.md#pnm-0006-introduce-discrete-conservation-before-the-full-conservation-law-module).

### What Lesson 11 now establishes

- A fixed control volume gives the integral balance, the outward-flux signs, and the differential equation for smooth fields. The inviscid Burgers example motivates keeping the integral statement when a jump develops.
- In the green-light problem, density 10 meets an empty road at $x=2$. With $u_{\max}=1$, the edges of the rarefaction reach 1.5 and 2.5 at $t=0.5$. The characteristic diagram and exact density profile give students a reference they can construct themselves.
- The backward-flux update leaves that particular jump frozen. Both initial states have zero flux, so every numerical difference is zero. In the red-light problem, approach density 5 meets a stopped queue of density 10 at $x=3$. Counting cars gives the Rankine–Hugoniot speed $s=-0.5$ and the back of the queue reaches $x=2.4$ at $t=1.2$. The characteristic diagrams explain why one initial jump spreads and the other persists.
- Classical Lax–Friedrichs uses both neighbors and produces the spreading green-light profile, with visible numerical diffusion. The optional two-step stencil sketch explores why densities occur in pairs for these initial data. The executable static plots and paper sketches serve the current output-free book and classroom workflow.
- The closing activity delegates a matched-time downstream count on 80, 160, and 320 intervals. The learner predicts the exact count from the segment balance, specifies the measurement, audits the agent’s cells, and judges the result. Trapezoidal integration here estimates a physical observable from nodal samples. Lesson 12 introduces a different discrete total when the unknowns become cell averages.

Use the [finished Lesson 11](../book/modules/03-wave/11-conservation-law.ipynb) as the source for notation, parameters, figures, and outcomes. Lesson 12 opens with its final red-light prediction.

## Traffic material recovered from the legacy module

The [legacy module overview](https://github.com/numerical-mooc/numerical-mooc/tree/master/lessons/03_wave) identifies four traffic notebooks. The following choices are based on their initializers, update formulas, experiments, and closing challenges.

| Legacy source | What is worth carrying forward | Destination |
| --- | --- | --- |
| `03_01_conservationLaw.ipynb` | Its green-light initializer **ramps** up toward the light. The steepening ramp and eventual backward-stencil failure answer a different question from the frozen two-state example. Its separate excessive-CFL experiment illustrates how the speed bound changes with the model parameters. | Keep the ramp as an optional instructor demonstration. Use the actual wave-speed bound again when choosing the Lesson 12 step. Lessons 7, 9, and 10 already give students practice with CFL and steepening. |
| `03_02_convectionSchemes.ipynb` | The red-light comparison asks whether a smaller step improves classical Lax–Friedrichs and whether a sharper second-order profile has impossible densities. Its closing challenge varies the density of traffic arriving at the queue. | Retain the resolution question and one unlimited scheme in Lesson 12. Keep the incoming-density challenge as a short transfer exercise. The odd–even question is already in Lesson 11. MacCormack and reversing its predictor direction remain optional comparisons. |
| `03_03_aBetterModel.ipynb` | The quadratic model puts maximum flux at half jam density, where cars travel at half free-flow speed. The cubic asks whether another speed at capacity is compatible with the assumed speed–density curve. Changing the flux changes capacity, characteristic speeds, the CFL bound, and shock predictions. | Preserve the model question as an optional extension. The inherited choice of a positive root at a prescribed capacity speed of $0.7u_{\max}$ needs a physical branch audit before reuse. Check the density at the maximum, endpoints, monotonic vehicle speed, and the speed bound. Empirical claims require traffic data. The full SymPy exercise falls outside the three core lessons. |
| `03_04_MUSCL.ipynb` | Its strongest progression is from a physical cell to two states meeting at each face, then to reconstruction, one-sided slopes, minmod, and staged time integration. It invites learners to try an interface flux on the green-light problem as well as the red-light shock. | Lesson 12 uses the cell geometry, shared fluxes, and local Riemann problem. Lesson 13 reuses the two reconstruction diagrams, the minmod rule, and the legacy two-stage time integration. |

The legacy red-light challenges have two different uses in this edition.

1. **How does the incoming density change the queue speed?** For the lesson’s flux $F(\rho)=\rho(1-\rho/10)$ and a stopped right state of 10, the jump balance simplifies to $s=-\rho_L/10$ for $0<\rho_L<10$. Changing the left state from 5 to 2.5 halves the upstream shock speed, even though disturbances on the approach now travel downstream. Lesson 12 closes with a paper prediction and a delegated comparison on 60 and 120 cells. This checks whether learners distinguish vehicle speed, characteristic speed, and shock speed.
2. **Does a smaller time step sharpen classical Lax–Friedrichs?** In the legacy comparison, the same step count at two Courant numbers also changes the final time. A short matched-time pilot at fixed spacing can isolate the effect. In classical LF the dissipation coefficient in the interface flux is $\Delta x/\Delta t$. Reducing the step also changes that coefficient. Reserve this comparison for a future edition.

## Lesson 12 — finite volumes and shock resolution

[Lesson 12](../book/modules/03-wave/12-finite-volumes.ipynb) starts with a road segment cut by the exact shock and derives a shared face flux from the vehicle balance. Students obtain one exact Godunov flux from the green-light rarefaction. They then recover the Lesson 11 neighbor average using the classical Lax–Friedrichs face flux with speed $\Delta x/\Delta t$. The lesson mentions the local wave-speed choice in Rusanov’s method. The worked code uses classical Lax–Friedrichs and Richtmyer, the two-step Lax–Wendroff method used in the legacy Sod exercise.

On the red-light benchmark, both methods conserve the vehicle count to roundoff after accounting for the end fluxes. Richtmyer gives a smaller integrated absolute error and a peak density near 12, above the jam density of 10. This is the motivation for limiting. The closing agent task changes the approach density and asks learners to audit exact cell averages when the shock cuts a cell.

## Lesson 13 — piecewise linear reconstruction with MUSCL

[Lesson 13](../book/modules/03-wave/13-muscl.ipynb) opens with a rising density profile and a full cell next to a jump. Learners tilt a line while preserving the cell average, see how an unrestricted slope can exceed the jam density, and use minmod to reconstruct two states at one face.

### Chunk 1 — reconstruct the density at every face (drafted)

Keep the four averages $[4,6,8,8]$, $\Delta x=0.1$ and $\Delta t=0.05$. At the middle face, constant reconstruction supplies $(6,8)$ and minmod supplies $(7,8)$. The classical Lax–Friedrichs flux changes from 0 to 0.85. Extend the paper example to all five faces using one ghost cell at each end, a loop over the physical cells, and two offset slices. Check the middle pair and its flux against the hand calculation. This is the indexing students need before advancing the solution.

### Chunk 2 — evolve the traffic with two-stage RK2 (next worked example)

Reuse the Shu–Osher RK2 formulation from the legacy MUSCL lesson. Write $L(q)$ for the net numerical inflow per cell divided by the cell width. Take a forward-Euler step to $q^*=q^n+\Delta t L(q^n)$, then average the original state with a second forward-Euler step from $q^*$.

$$
q^{n+1}=\tfrac12 q^n+\tfrac12\left(q^*+\Delta t L(q^*)\right).
$$

Reapply the boundary data and recompute slopes, face states, and fluxes at the intermediate stage. Provide the implementation. Use the red-light case from Lesson 12 with 80 cells on $[0,4]$, densities 5 and 10, a jump at 3, and an exact shock at 2.4 at $t=1.2$. Pilot the 48-step setting first. Check both stages, and use the half-weighted boundary fluxes from both stages in the balance. If the step needs adjusting, rerun the comparisons at the agreed setting.

Show one plot with exact cell averages, classical Lax–Friedrichs, Richtmyer, and MUSCL. Reuse the integrated absolute error, density extrema, and balance residual. Ask whether this calculation reduces smearing while keeping densities physical. Several parts of the algorithm change between these runs, so use the next investigation to isolate the effect of the slope.

### Chunk 3 — does the limiter always help? (independent agent activity)

Students predict the three reconstructions on a ramp and beside a jump. They write a compact brief commissioning three runs with zero slopes, unlimited centered slopes, and minmod. Hold the flux, RK2 integrator, initial data, boundary states, grid, time step, and observation time fixed. In particular, the zero-slope case uses RK2 here. The Lesson 12 Lax–Friedrichs run used a single forward-Euler update.

Have the agent restate the controls and draft unexecuted comparison cells. Learners check the slope calculation and its use at both stages, execute the cells, and reproduce one reported measurement from a saved profile. Compare the profiles, extrema, and integrated errors. Ask what the limiter gains and what it costs, with a short agent record supporting the verdict. Close by asking how a face update changes when the conserved state contains mass, momentum, and energy.

## Capstone — Sod’s first shock-tube test

Carry the Richtmyer face predictor from Lesson 12 into the one-dimensional Euler system. The legacy assignment uses a tube on $[-10,10]$ m, a diaphragm at zero, $\gamma=1.4$, primitive states $(\rho,u,p)=(1,0,100000)$ and $(0.125,0,10000)$ in SI units, and $t=0.01$ s. Preserve those units when preparing the independent reference.

Introduce conserved density, momentum, and total energy per volume, the ideal-gas pressure recovery, the vector flux, and the wave speeds $u-c,u,u+c$. Ask learners to identify the rarefaction, contact, and shock in the reference. Specify what the candidate stores and match the comparison to that representation. Check pressure and density at intermediate and final states, balances of all three conserved quantities including boundary fluxes, and wave positions under refinement. Delegate a bounded review of the candidate solver. The final judgment and its independent evidence belong to the learner. A system MUSCL solver is an optional later extension. Align the assessed deliverable with the [capstone design](Assessment-and-Capstone-Design.md).

## Development order and review gates

1. **Check the reconstruction.** Verify the four-cell example, slopes on rising and falling ramps, and the pairing at both boundaries. Keep the teaching code visible in the notebook.
2. **Pilot Chunks 2 and 3 together before polishing either.** The prior import audit found a negative density with the old MUSCL step for $[0,0,0,5,7,7]$, fixed endpoints 0 and 7, and $\Delta x=\Delta t=0.04$. It also found larger integrated error for legacy MUSCL/RK2 than LF/Euler on some grids. Recheck the actual implementation and step restriction. Record any failure at the stage where it occurs. Let the measured results determine the classroom claims.
3. **Protect time for the Sod workshop.** Prepare the candidate and independent reference early. Work through one state conversion and flux by hand in class. Verify units, wave positions, sampling, and tolerances before issuing the capstone brief.
4. **Integrate each finished chapter.** Validate the notebook, execute from a fresh kernel, clear outputs, and review the figures, mathematics, and cross-references in MyST before adding the chapter to the index.

## Future edition

- Add a smooth periodic translation test with exact cell averages and a grid sequence to investigate convergence order away from shocks.
- Compare the classical Lax–Friedrichs coefficient with a local Rusanov speed bound and revisit the fixed-grid time-step question. Explore additional slope limiters if the comparison exposes a useful tradeoff.
- Develop the strong-stability-preserving argument for RK2 and the sufficient forward-Euler restriction for the particular spatial discretization and boundary treatment.
- Retain the legacy MacCormack and one-step Lax–Wendroff derivations, cubic traffic model audit, and a possible MUSCL extension to Euler as optional material for a longer offering.

Follow the [notebook-first architecture](Notebook-First-Code-Architecture.md) and the course’s [specification-driven delegation practice](../book/appendices/agent-use.md). The [Riemann book traffic chapter](https://faculty.washington.edu/rjl/riemann_book/Traffic_flow.html) serves as background reading for the wave patterns. Develop the course’s exposition, code, and characteristic plots independently. The original course notebooks remain the source for legacy exercises and attributed course figures.
