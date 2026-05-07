# ParFlow Physics and Numerics

The equations ParFlow integrates and the numerical machinery used to do so.
This page is the connective tissue between the user manual chapter
`models.rst` and the implementation under `pfsimulator/parflow_lib/`.

---

## Three solver modes

ParFlow operates in three modes, set by `pfset Solver`:

| Mode | Equation | When to use |
|------|----------|-------------|
| **IMPES** (Implicit Pressure Explicit Saturation) | Steady-state or transient saturated, single or multi-phase | Aquifer problems, transport-only studies, legacy Forsyth and LLNL benchmarks |
| **RICHARDS** | Richards equation (variably saturated) | Any unsaturated zone, surface-subsurface coupling, CLM coupling |
| **LB** (Lattice Boltzmann) | LBM transport | Specialized solute transport applications |

`Solver.LSM CLM` adds the Common Land Model on top of RICHARDS for the land
surface energy and biogeochemistry budget.

---

## Steady-state saturated groundwater flow

For fully saturated, single-phase flow with mobility set to saturated
hydraulic conductivity, ParFlow solves:

```
div(q) = Q(x)
q = -K grad(H)
```

where `q` is the Darcy flux `[L^2/T]`, `K` is the saturated hydraulic
conductivity tensor `[L/T]`, `H` is head potential `[L]`, and `Q` is a
source-sink term. Set `Solver Impes` and configure the relative
permeability and viscosity to unity. The IMPES solver returns pressure-head
`p`, which contains a hydrostatic gradient in z.

---

## Richards equation (variably saturated)

The form implemented in ParFlow is:

```
S(p) S_s d p / d t
- d ( S(p) rho(p) phi ) / d t
- div ( K(p) rho(p) ( grad p - rho(p) g ) )
= Q
```

Notation:

| Symbol | Meaning | Units |
|--------|---------|-------|
| p | pressure-head of water | [L] |
| S(p) | water saturation | [-] |
| S_s | specific storage coefficient | [1/L] |
| phi | porosity | [-] |
| K(p) | hydraulic conductivity tensor | [L/T] |
| rho(p) | water density | [M/L^3] |
| g | gravitational acceleration vector | [L/T^2] |
| Q | volumetric source-sink (wells, surface fluxes) | [L^3/T] |

Hydraulic conductivity factors as:

```
K(p) = k_bar * k_r(p) / mu
```

where `k_bar` is the saturated permeability tensor, `k_r(p)` is relative
permeability, and `mu` is dynamic viscosity. Saturation and relative
permeability use either the van Genuchten or the Haverkamp constitutive
relations (`Phase.RelPerm.Type` and `Phase.Saturation.Type`).

Boundary conditions:

```
p   = p_D       on Dirichlet patches (Gamma^D)
-K(p) grad p . n = g_N     on Neumann   patches (Gamma^N)
```

with an initial condition `p(x, 0) = p^0(x)`. Air phase is passive.

---

## Hydraulic conductivity tensor

ParFlow supports anisotropic conductivity in three forms set by
`Perm.TensorType`:

| `Perm.TensorType` | Meaning |
|-------------------|---------|
| `TensorByGeom` | Per-geometry diagonal tensor: `Geom.<name>.Perm.TensorValX/Y/Z` |
| `TensorByFile` | Read full tensor components from PFB files via `Geom.<name>.Perm.TensorFileX/Y/Z` (note: key was renamed from `TensorByFileX` in 3.13.0) |
| `TensorByFunction` | Analytic tensor function |

Permeability values themselves are set per-geometry via:

```tcl
pfset Geom.domain.Perm.Type     Constant
pfset Geom.domain.Perm.Value    1.0e-5
```

or read from PFB:

```tcl
pfset Geom.domain.Perm.Type     PFBFile
pfset Geom.domain.Perm.FileName "perm.pfb"
```

---

## Terrain-following grid

To simulate watersheds where the subsurface mesh follows topography rather
than aligning to z-axis planes, set:

```tcl
pfset Solver.TerrainFollowingGrid                    True
pfset TerrainFollowingGrid.SlopeUpwindFormulation    Upwind
```

This rotates Darcy's law:

```
q_x = K(p) rho(p) ( cos(theta_x) d p / d x  +  sin(theta_x) )
```

with `theta_x = arctan(S_0,x)` and likewise for `theta_y`. Slopes come from
the `TopoSlopesX/Y` keys.

`SlopeUpwindFormulation` options:

| Value | Behavior | Compatible with |
|-------|----------|-----------------|
| `Original` | Cell-centered slope average across faces; includes `sin(theta)` | `OverlandFlow` BC |
| `Upwind` | Face-centered slope; removes the `sin(theta)` term | `OverlandKinematic`, `OverlandDiffusive` BCs |
| `UpwindSine` | Face-centered slope; keeps `sin(theta)` term | `OverlandKinematic`, `OverlandDiffusive` BCs |

Mismatching the slope formulation with the overland BC silently breaks mass
balance. Stick with the matched pairs.

The variable `dz` capability (`Solver.Nonlinear.VariableDz`) plus terrain
following lets you concentrate cells near the surface and dramatically
reduce cell counts on steep watersheds.

---

## Flow barriers

The `FBx`, `FBy`, `FBz` dimensionless multipliers reduce flow across
specified cell faces, equivalent to the Hydraulic Flow Barrier feature in
other models:

```
q_x = FB_x * K(p) rho(p) ( cos(theta_x) d p / d x + sin(theta_x) )
```

Use to represent thin geologic barriers, levees, or dams that should not be
resolved by mesh refinement.

---

## Overland flow

Surface flow uses the kinematic-wave approximation. Continuity in 2D:

```
d psi_s / d t = div ( v psi_s ) + q_r(x)
```

with `psi_s` the surface ponding depth, `v` the depth-averaged velocity,
`q_r` the source (rainfall) rate. Manning's equation provides the
depth-discharge relation:

```
v_x = - sqrt(S_f,x) / n  *  psi_s^(2/3)
v_y = - sqrt(S_f,y) / n  *  psi_s^(2/3)
```

with `n` the Manning roughness coefficient `[T/L^(1/3)]`.

In the kinematic approximation the friction slope equals the bed slope
`S_f,i = S_o,i`. The diffusive variant retains a pressure-gradient term in
the momentum balance.

ParFlow couples surface and subsurface by setting the surface pressure equal
to the top-cell pressure and exchanging flux via the overland flow boundary
condition:

```
- K(psi) grad psi . n  =  d max(psi, 0) / d t  -  div ( v max(psi, 0) ) - q_r(x)
```

The `max(psi, 0)` operator activates the surface flow only when ponding
exists.

### Three overland boundary conditions

Set on the upper patch via `Patch.<top>.BCPressure.Type`:

| Type | Slope formulation | Notes |
|------|-------------------|-------|
| `OverlandFlow` | Original (cell-centered) | The legacy implementation. Always available. Use with `SlopeUpwindFormulation Original`. |
| `OverlandKinematic` | Upwind / UpwindSine | Modern kinematic-wave, face-centered slopes, mass-conservative on irregular domains. |
| `OverlandDiffusive` | Upwind / UpwindSine | Diffusive-wave (adds pressure-gradient term in momentum balance). Better for low-slope or backwater problems. |

Pick the modern variants for new work. The legacy `OverlandFlow` is kept for
backward compatibility with older Kollet and Maxwell 2006 reproductions.

---

## Multi-phase flow (IMPES)

Mass balance per phase i:

```
d ( phi rho_i S_i ) / d t  +  div ( rho_i q_i ) = Q_i
q_i = - lambda_i ( grad p_i - rho_i g )
```

with phase mobility `lambda_i = k_bar k_r,i / mu_i`. Saturations sum to
unity and capillary pressures relate the phase pressures. Pick this when
modeling water + air or water + NAPL transport. IMPES is the only solver
that supports multi-phase.

---

## Transport equations

Solute transport (advection-dispersion-reaction) is solved on top of the
flow field:

```
d ( phi S_i rho_i c_k,i ) / d t
+ div ( rho_i q_i c_k,i )
= - lambda_k phi S_i rho_i c_k,i
+ R_k
```

with `c_k,i` the concentration of contaminant k in phase i, `lambda_k` the
first-order decay constant, and `R_k` reaction terms. Configured via the
`Contaminants.*` keys and `PhaseConcen.*`.

---

## Numerical methods

### Spatial discretization

ParFlow uses a cell-centered finite-volume scheme on a structured Cartesian
grid (with optional terrain-following deformation). Hydraulic conductivities
between cells use harmonic averaging. The default upwinding for advective
terms is first-order upwind; the overland boundary uses an explicit upwind
treatment of the kinematic wave.

### Time integration

| Solver | Time scheme |
|--------|-------------|
| IMPES | Explicit saturation update, implicit pressure solve |
| Richards | Fully implicit backward Euler |
| Overland flow | Implicit (coupled with Richards) |

The Richards time step is set by `TimeStep.Type` and `TimeStep.Value`.
Adaptive options exist (`TimeStep.Type Growth`).

### Nonlinear solver: Newton-Krylov via KINSOL

For Richards and coupled surface-subsurface, ParFlow uses the inexact
Newton-Krylov method as implemented in KINSOL (either the embedded copy or
the modern SUNDIALS version via `SUNDIALS_ROOT`).

```
F(p^{n+1}) = 0     <- Richards residual
J(p^{n+1}) dp = -F
p^{n+1} = p^n + dp
```

Forcing term `eta` controls how loosely the linear solve approximates the
Newton direction:

```tcl
pfset Solver.Nonlinear.EtaChoice      EtaConstant   ;# or Walker1, Walker2
pfset Solver.Nonlinear.EtaValue       1e-3
pfset Solver.Nonlinear.MaxIter        20
pfset Solver.Nonlinear.ResidualTol    1e-6
```

`Solver.Nonlinear.UseJacobian True` switches from a matrix-free approximation
to an analytic Jacobian; required to use MGSemi as a preconditioner with
true-Jacobian and the only path that supports overland-flow boundary
conditions on GPU (3.14.1+).

### Linear solver: Krylov + Hypre preconditioner

The linear solve at each Newton step uses GMRES (or BiCGStab) preconditioned
by one of:

| Preconditioner | Source | Notes |
|----------------|--------|-------|
| `PFMG` | Hypre semi-coarsening multigrid | Default. Strong on structured grids. |
| `SMG` | Hypre semi-coarsening multigrid (alternative) | Slower but more robust on stiff problems. |
| `MGSemi` | Hypre semi-coarsening multigrid for overland flow | Required preconditioner on GPU; supports overland BC with true Jacobian (3.14.1+). |

```tcl
pfset Solver.Linear.Preconditioner             PFMG
pfset Solver.Linear.KrylovDimension            20
pfset Solver.Linear.MaxRestarts                8
pfset Solver.Linear.Preconditioner.PFMG.MaxIter         1
pfset Solver.Linear.Preconditioner.PFMG.NumPreRelax     1
pfset Solver.Linear.Preconditioner.PFMG.NumPostRelax    1
```

Hypre version compatibility: ParFlow 3.13.0 uses Hypre 2.26.0; ParFlow
3.14.1 supports Hypre 2.33.0 and uses it in the default test configuration.
Always link against the same Hypre version your CMake configure resolved.
See `debugging.md` for symptoms of mismatch.

---

## Water balance and conservation

ParFlow's Water Balance section in `models.rst` derives the global mass
budget that the run prints periodically. Components include:

- Subsurface storage change
- Overland storage change
- Inflow / outflow across each patch
- Source-sink contributions (wells, evapotranspiration)
- Numerical residual

The 3.14.1 release added enforcement that compressible storage cannot go
negative under negative pressure-head, removing a class of physically
unrealistic results.

To monitor water balance offline:

```python
from parflow.tools.hydrology import water_balance
```

or use the C utility `water_balance.c` under `pftools/`.

---

## Reservoirs (3.14.1+)

ParFlow now has initial reservoir support: a node-based representation of
storage with controlled inflow and outflow. Restricted to box domains and
some terrain-following grids where the top of the domain coincides with the
top of the grid. See the Reservoirs section of the user manual.

---

## SAMRAI grids (legacy, beta)

For domains with large inactive regions (e.g. watershed boundaries inside a
bounding box), ParFlow can use SAMRAI to support multi-subgrid-per-process
decomposition that follows the active mask. Build with `--with-samrai=...`
and use `pfdistondomain` instead of `pfdist`. This path is documented in
`README-SAMRAI.md` and is in beta. CLM and WRF coupling restrict to a single
subgrid per processor.

---

## Where to next

- Compose your first input deck: `running-simulations.md`
- Add the land surface budget: `coupling-with-clm.md`
- Move to GPU once the CPU run is stable: `gpu-and-performance.md`
- Diagnose KINSOL non-convergence or mass-balance drift: `debugging.md`
- Read the output: `output-formats.md`
