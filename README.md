<p align="center">
  <img src="media/hit_vorticity_banner.png" width="100%" alt="Vortex tubes in homogeneous isotropic turbulence, computed with the solver's pseudo-spectral DNS core">
</p>

<h1 align="center">Fiber_DNS_SBT</h1>

<p align="center">
  <b>Two-way-coupled direct numerical simulation of inertial slender fibers settling through turbulence</b><br>
  pseudo-spectral DNS &nbsp;·&nbsp; inertial slender-body theory &nbsp;·&nbsp; Fortran + MPI
</p>

<p align="center">
  <img alt="Fortran" src="https://img.shields.io/badge/Fortran-90%2B-734F96?logo=fortran&logoColor=white">
  <img alt="MPI" src="https://img.shields.io/badge/parallel-MPI-0B5394">
  <img alt="Method" src="https://img.shields.io/badge/method-pseudo--spectral%20DNS%20%2B%20SBT-2E7D32">
  <a href="https://arxiv.org/abs/2607.02993"><img alt="arXiv" src="https://img.shields.io/badge/arXiv-2607.02993-B31B1B?logo=arxiv&logoColor=white"></a>
  <img alt="APS DFD 2026" src="https://img.shields.io/badge/APS%20DFD%202026-talk%20L26-1F6FEB">
  <img alt="Source" src="https://img.shields.io/badge/source-released%20on%20publication-lightgrey">
</p>

---

Long, thin particles such as ice crystals, pollen, microplastic filaments and industrial fibers are carried by turbulent flows everywhere. How they **tilt, tumble and settle** decides how far they travel and how much they change the flow around them. Most simulations treat such fibers as points in Stokes flow. This code does not: each fiber is **longer than the smallest eddies**, settles at a **finite Reynolds number**, and **pushes back on the turbulence**.

`Fiber_DNS_SBT` couples a pseudo-spectral DNS of forced homogeneous isotropic turbulence (HIT) to an **inertial slender-body theory** ([Joshi et al., arXiv:2607.02993](https://arxiv.org/abs/2607.02993)). The fiber thickness is never resolved on the grid. The force along every fiber comes from the slender-body theory (SBT) and is fed back to the fluid, and this coupling is iterated to convergence at every time step.

<table>
  <tr>
    <td width="50%"><img src="media/hit_fibers_settling.gif" width="100%" alt="Eight fibers settling through turbulence in a periodic box"></td>
    <td width="50%"><img src="media/hit_vorticity_orbit.gif" width="100%" alt="Rotating view of vortex tubes in homogeneous isotropic turbulence"></td>
  </tr>
  <tr>
    <td valign="top"><sub><b>Fibers settling through turbulence.</b> Eight fibers (L/η ≈ 11, Ar = 20) in the two-way-coupled DNS at Re<sub>λ</sub> ≈ 30. Positions and orientations are the solver's output. The view is rotated so that gravity, which is oblique to the periodic box, points down. Colour shows alignment with gravity; trails show the last 12 time units.</sub></td>
    <td valign="top"><sub><b>The turbulence they settle through.</b> Surfaces of constant vorticity magnitude (2.6 ω<sub>rms</sub>) in a 128³ forced-HIT snapshot computed with the solver's pseudo-spectral core, coloured by the vertical vorticity component. The camera orbits a single instant.</sub></td>
  </tr>
</table>

## At a glance

| | |
|---|---|
| **Carrier flow** | Forced HIT in a triply periodic box: pseudo-spectral DNS on 64³ to 512³ grids, Re<sub>λ</sub> = 25 to 94 |
| **Fibers** | Rigid slender spheroids with aspect ratio κ = 50, length L/η = 2 to 11 and Archimedes number Ar = 1 to 200 (settling Reynolds number Re<sub>l</sub> = 0.9 to 78) |
| **Fiber hydrodynamics** | Inertial SBT with Reynolds-number-dependent inner drag coefficients; optional fiber inertia |
| **Coupling** | Two-way. The SBT sees the DNS velocity with each fiber's singular Stokes self-interaction removed, so the DNS supplies the turbulence, the flow due to other fibers, and the inertial (Oseen-like) part of each fiber's own disturbance |
| **Periodic images** | Ewald summation restores the periodic Stokes contribution of image fibers |
| **Parallelism** | MPI domain decomposition over 2<sup>d</sup> ranks, with hand-written MPI-distributed radix-2 FFTs (no external FFT library) |
| **Code** | About 7,900 lines of Fortran (source released on publication, see [Code availability](#code-availability)) |
| **Compute** | Production runs on Bridges-2 at the Pittsburgh Supercomputing Center through an ACCESS allocation |

## How the coupling works

```mermaid
flowchart TB
    DNS["<b>Pseudo-spectral DNS</b><br/>forced HIT, RK2 time stepping,<br/>dealiased nonlinear term"]
    VEL["<b>Velocity on each fiber axis</b><br/>self-Stokeslet removed in Fourier space;<br/>periodic images by Ewald sums"]
    SBT["<b>Inertial SBT</b><br/>integral equation for the<br/>force per unit length f(s)"]
    MOT["<b>Fiber motion</b><br/>U, Ω and p from force<br/>and torque balance"]
    FORCE["<b>Body force</b><br/>−f(s) spread to the grid<br/>along each fiber"]
    DNS --> VEL --> SBT --> MOT
    MOT -- "iterate to convergence<br/>every time step" --> SBT
    SBT --> FORCE --> DNS
```

1. The current estimate of the force along every fiber is spread to the grid and transformed to Fourier space.
2. The DNS advances the fluid, including the fiber forcing.
3. The non-singular fluid velocity is reconstructed and interpolated along each fiber axis.
4. The inertial SBT integral equation returns an updated force distribution. The fiber translational and rotational velocities follow from force and torque balance.
5. Steps 1 to 4 repeat until the force converges; then the fibers move.

The details are in [`docs/theory.md`](docs/theory.md) (governing equations), [`docs/numerics.md`](docs/numerics.md) (discretization, dealiasing, domain decomposition, Ewald sums, iteration) and [`docs/input_parameters.md`](docs/input_parameters.md) (every input parameter).

## Selected results

These results come from 40 settling cases plus neutrally buoyant and quiescent-fluid reference runs. They were presented at the APS Division of Fluid Dynamics meeting in November 2026, and a paper is in preparation.

### 1. Validation: a single fiber in still fluid

<p align="center"><img src="media/fig_quiescent.png" width="92%" alt="Settling velocity and rotation rate of a single fiber in quiescent fluid"></p>

<sub>A single fiber (κ = 50) settling from near-vertical to broadside in quiescent fluid, computed with the same coupled solver. (a) Vertical velocity relative to the broadside value U<sub>T,g</sub>; the dotted line is the Stokes slender-body result 1 + cos²θ. (b) Rotation rate relative to its value at 45°; the dotted line is the Re<sub>l</sub> → 0 limit, sin 2θ. (c) Rotation rate at 45° against the settling Reynolds number: it follows the small-Re<sub>l</sub> theory 5Re<sub>l</sub>²/(8 ln 2κ) only near Re<sub>l</sub> ≈ 1 and grows roughly as 0.15 Re<sub>l</sub> beyond it.</sub>

### 2. One parameter controls fiber orientation in turbulence

<p align="center"><img src="media/fig_c2t.png" width="92%" alt="Mean-square alignment of fibers with gravity against the settling factor"></p>

<sub>(a) ⟨cos²θ⟩ falls from the isotropic value 1/3 to O(10<sup>−2</sup>) as the <b>settling factor</b> S<sub>F</sub> grows. S<sub>F</sub> is the quiescent sedimentation-induced rotation rate divided by the r.m.s. turbulent rotation rate of a neutrally buoyant fiber of the same length, and it largely collapses runs spanning a factor of 5 in fiber length and 4 in Re<sub>λ</sub>. Colours denote Re<sub>λ</sub>, symbols denote L/η; the black line is a minimal stochastic model. (b) The model, built only from quiescent and neutrally buoyant simulations, predicts the alignment of fibers with L/η ≈ 10. It over-predicts the alignment of shorter, rapidly settling fibers, because the sedimentation-induced rotation in turbulence is only 30 to 80% of its quiescent value and because settling shortens the time over which a fiber feels a given turbulent rotation. Dotted lines: factor of 2.</sub>

### 3. Turbulence makes fibers settle faster

<p align="center"><img src="media/fig_settling.png" width="72%" alt="Mean settling velocity normalized by the quiescent value against the settling factor"></p>

<sub>Mean settling velocity relative to the quiescent broadside value: fibers settle up to <b>1.8×</b> faster than in still fluid. Within statistical error the enhancement is the sum of two effects: turbulence shifts fibers towards faster, more inclined orientations, and fibers preferentially sample downward-moving fluid (0.2 to 0.45 U<sub>T,g</sub> for S<sub>F</sub> ≈ 0.2 to 0.6). Filled symbols: the first 300 time units after insertion; small open symbols: full averaging windows; 95% confidence intervals.</sub>

### 4. Fibers move energy across scales

<p align="center"><img src="media/fig_budget.png" width="92%" alt="Scale-by-scale energy exchange between neutrally buoyant fibers and turbulence"></p>

<sub>Fiber contribution to the spectral energy budget for neutrally buoyant fibers. (a) Power delivered by the fibers to all wavenumbers above k, normalized by φε (φ: fiber volume fraction, ε: dissipation rate); its value at the smallest k is the total. (b) Premultiplied fiber power spectrum. The fibers extract energy from scales kη ≲ 1 and return part of it at kη ≳ 1, at a net rate of 22 to 30 φε.</sub>

<details>
<summary><b>More: turbulence statistics of the DNS</b></summary>
<br>
<p align="center"><img src="media/fig_turbulence.png" width="92%" alt="Energy spectra and spectral flux of the DNS"></p>
<sub>(a) Energy spectra in Kolmogorov units for the neutrally buoyant runs at Re<sub>λ</sub> ≈ 24 to 94; the dashed line is 1.6(kη)<sup>−5/3</sup>. (b) Energy flux through wavenumber k (solid) and cumulative dissipation (dashed); only the lowest shell is forced. The example case in <a href="examples/"><code>examples/</code></a> adds a video and time series of kinetic energy, dissipation rate and r.m.s. velocity.</sub>
</details>

## Repository contents

```text
.
├── docs/
│   ├── theory.md             governing equations: fluid, fibers, inertial SBT, coupling
│   ├── numerics.md           pseudo-spectral solver, dealiasing, MPI layout, Ewald sums, iteration
│   └── input_parameters.md   parameter-by-parameter reference for the namelist input
├── examples/                 example run: video and turbulence statistics (Re_λ ≈ 55, 128³)
├── input/input_file          representative namelist input
├── media/                    figures and animations used in this README
├── scripts/                  Makefile and example MPI run script
└── CITATION.cff
```

## Code availability

The Fortran source is kept in a private repository until the associated papers are published, and will be released here afterwards. This repository already holds the full theoretical and numerical documentation, a representative input file, example output and the build and run scripts. If you would like to use the code for research before then, please get in touch.

<details>
<summary><b>Build and run (once the source is released)</b></summary>
<br>

**Requirements:** an MPI Fortran compiler (e.g. `mpifort`), an MPI implementation, BLAS, LAPACK, ScaLAPACK and Make; MATLAB or Python for optional post-processing. The supplied Makefile targets Ubuntu or WSL (`-lscalapack-openmpi -llapack -lblas`); adjust the library names for your HPC software stack.

The Makefile in `scripts/` compiles the `.f90` files in the folder it is run from, so place it next to the source files:

```bash
make          # builds ./fiber_in_HIT_prog
make clean    # removes objects, modules and the executable
```

The number of MPI ranks must match the decomposition in the input file: N<sub>proc</sub> = 2<sup>dproc</sup> with dproc = d<sub>x</sub> + d<sub>y</sub> + d<sub>z</sub>. The sample input uses dproc = 6:

```bash
cp input/input_file .              # the executable reads ./input_file
mpirun -np 64 ./fiber_in_HIT_prog  # or: bash scripts/run_example.sh
```

The namelist sets the grid and MPI decomposition, time stepping and output intervals, box size, dealiasing, fluid and fiber properties, number of fibers and axial SBT resolution, initial fiber state, gravity and external forces, interpolation order and turbulence forcing.

**Before trusting a new run,** check convergence with respect to grid resolution (k<sub>max</sub>η), time step, fiber-axis resolution, interpolation order, Ewald cutoff, dealiasing method, coupling tolerance and MPI decomposition.
</details>

## Publications and talks

- A. Joshi, A. Roy, A. Sharma and D. L. Koch, *An inertial slender-body theory*, [arXiv:2607.02993](https://arxiv.org/abs/2607.02993) (2026). The fiber model used in this code.
- A. Joshi and D. L. Koch, *Two-way-coupled DNS of settling slender fibers in homogeneous isotropic turbulence*, APS Division of Fluid Dynamics Annual Meeting, session L26, November 23, 2026.
- A. Joshi and D. L. Koch, paper on the coupled fiber–turbulence simulations, in preparation.

**Companion code:** [BeyondJeffery](https://github.com/aj-2801/BeyondJeffery), the inertial slender-body solver for a single fiber in a general linear flow (shear, extension, settling).

## Citation

If this work is useful to you, please cite the inertial SBT paper above. GitHub's **Cite this repository** button (generated from [`CITATION.cff`](CITATION.cff)) gives a citation for the code; it will be updated when the coupled-solver paper appears.

## Authors

**Anmol Joshi** and **Donald L. Koch**<br>
Robert Frederick Smith School of Chemical and Biomolecular Engineering, Cornell University, Ithaca, NY, USA

## License

No license has been assigned yet. You may view the material here, but reuse, modification or redistribution needs the authors' permission. A license will be added when the source code is released.
