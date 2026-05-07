# Running ParFlow Simulations

ParFlow runs are driven by a TCL or Python input deck. Both flavors write
the same `<runname>.pfidb` text database that the C executable consumes. This
page covers the workflow end to end: choosing a solver, setting up a domain,
distributing input files, launching in parallel, and post-processing.

---

## Step 1: Pick a solver

| Solver key | Use case |
|------------|----------|
| `Solver Impes` | Steady-state, fully-saturated, single-phase or multi-phase tracer transport. Fast. The historical default. |
| `Solver Richards` | Variably-saturated subsurface flow (Richards equation). Required for any unsaturated zone, surface-subsurface coupling, or CLM coupling. |

The IMPES solver predates Richards and is mostly used for legacy benchmarks
(Forsyth, LLNL) and steady-state aquifer problems. Richards is the modern
default for hydrology applications.

To enable surface-subsurface coupling, set the patch boundary condition on
the top patch:

```tcl
pfset Patch.z-upper.BCPressure.Type   OverlandFlow
# or OverlandKinematic, OverlandDiffusive
```

`OverlandFlow` requires `Solver Richards`. The three overland variants are
covered in `physics-and-numerics.md`.

To turn on CLM:

```tcl
pfset Solver.LSM   CLM
```

CLM also requires `Solver Richards` and the executable must have been built
with `PARFLOW_HAVE_CLM=ON`. See `coupling-with-clm.md`.

---

## Step 2: TCL workflow

The TCL workflow is the original ParFlow interface. Every input deck is a
TCL script that loads the `parflow` package and issues `pfset` commands.

```tcl
# my_run.tcl
lappend auto_path $env(PARFLOW_DIR)/bin
package require parflow
namespace import Parflow::*

pfset FileVersion 4

# Process topology (must divide grid sizes)
pfset Process.Topology.P 1
pfset Process.Topology.Q 1
pfset Process.Topology.R 1

# Computational grid
pfset ComputationalGrid.Lower.X  0.0
pfset ComputationalGrid.Lower.Y  0.0
pfset ComputationalGrid.Lower.Z  0.0
pfset ComputationalGrid.DX       1.0
pfset ComputationalGrid.DY       1.0
pfset ComputationalGrid.DZ       0.5
pfset ComputationalGrid.NX       50
pfset ComputationalGrid.NY       50
pfset ComputationalGrid.NZ       20

# Geometry: a single Box
pfset GeomInput.Names             "domain_input"
pfset GeomInput.domain_input.InputType  "Box"
pfset GeomInput.domain_input.GeomName   "domain"
pfset Geom.domain.Lower.X  0.0
pfset Geom.domain.Lower.Y  0.0
pfset Geom.domain.Lower.Z  0.0
pfset Geom.domain.Upper.X  50.0
pfset Geom.domain.Upper.Y  50.0
pfset Geom.domain.Upper.Z  10.0
pfset Geom.domain.Patches  "left right front back bottom top"

# Permeability, porosity, phase, gravity, timing, BCs, ...
# (see examples/example_richards.tcl for a complete deck)

pfset Solver Richards

# Distribute any input PFB files
pfdist slopex.pfb
pfdist slopey.pfb

# Run
pfrun my_run

# Gather distributed output back to global PFBs
pfundist my_run
```

Launch:

```bash
tclsh my_run.tcl
```

For parallel execution the TCL script also accepts `argv` so the conventional
test scripts use:

```bash
tclsh default_single.tcl 2 2 1
```

where `2 2 1` is the process topology consumed by `Process.Topology.P/Q/R`.

---

## Step 3: Python workflow

The modern Python interface uses the `Run` class. Attribute access maps
directly to the dotted ParFlow key hierarchy.

```python
# my_run.py
from parflow import Run
from parflow.tools.fs import mkdir, get_absolute_path

run = Run("my_run", __file__)

run.FileVersion = 4

run.Process.Topology.P = 1
run.Process.Topology.Q = 1
run.Process.Topology.R = 1

run.ComputationalGrid.Lower.X = 0.0
run.ComputationalGrid.Lower.Y = 0.0
run.ComputationalGrid.Lower.Z = 0.0
run.ComputationalGrid.DX = 1.0
run.ComputationalGrid.DY = 1.0
run.ComputationalGrid.DZ = 0.5
run.ComputationalGrid.NX = 50
run.ComputationalGrid.NY = 50
run.ComputationalGrid.NZ = 20

run.GeomInput.Names = "domain_input"
run.GeomInput.domain_input.InputType = "Box"
run.GeomInput.domain_input.GeomName = "domain"
run.Geom.domain.Lower.X = 0.0
# ...

run.Solver = "Richards"

# Distribute input PFBs
run.dist("slopex.pfb")
run.dist("slopey.pfb")

# Run
out_dir = get_absolute_path("out/my_run")
mkdir(out_dir)
run.run(working_directory=out_dir)
```

Launch:

```bash
python my_run.py
```

The Python interface validates keys against the catalog generated from
`pf-keys/definitions/`. Typos that would silently slip through TCL fail
loudly in Python, which makes it the preferred interface for new work.

---

## Step 4: Distribute input files

ParFlow stores 3D arrays in the PFB binary format (see `output-formats.md`).
Before a parallel run, every input PFB referenced by the deck must be split
into per-process chunks via `pfdist`:

```tcl
pfdist slopex.pfb       # creates slopex.pfb.dist
pfdist slopey.pfb       # creates slopey.pfb.dist
pfdist subsurface.pfb
```

```python
run.dist("slopex.pfb")
run.dist("slopey.pfb")
run.dist("subsurface.pfb")
```

After the run, gather distributed output back into single PFBs with
`pfundist` (TCL) or `run.undist()` (Python).

If `Process.Topology` does not evenly divide `NX/NY/NZ`, distribution still
works but a long-standing Python bug (fixed in 3.14.1) gave incorrect
chunking. Pick topologies that divide cleanly when possible.

---

## Step 5: Process topology and parallelism

The product `P*Q*R` is the total MPI rank count. ParFlow assigns one rank per
subgrid:

```tcl
pfset Process.Topology.P 4    # X
pfset Process.Topology.Q 4    # Y
pfset Process.Topology.R 1    # Z (typically 1; CLM requires R=1)
```

Launch through whatever your MPI launcher is. ParFlow auto-detects mpiexec
vs mpirun vs srun vs aprun at CMake time. Override with:

```bash
cmake .. -DMPIEXEC="srun" -DMPIEXEC_NUMPROC_FLAG="-n"
```

Or override the launcher per run from inside the input deck:

```tcl
pfset Process.Command "mpiexec -cpu-set 1 -n %d parflow %s"
```

`%d` is replaced by `P*Q*R`, `%s` by the run name.

OpenMP threads multiply on top of MPI ranks (only when built with
`PARFLOW_ACCELERATOR_BACKEND=omp`):

```bash
export OMP_NUM_THREADS=7
tclsh default_single.tcl 2 2 1     # 4 MPI ranks * 7 threads = 28 cores
```

CUDA builds typically run one MPI rank per GPU. The mapping is
`cudaSetDevice(node_local_rank % local_num_devices)`. See
`gpu-and-performance.md`.

---

## Step 6: Walk through `examples/`

The `examples/` directory ships standalone working decks for many situations:

| Script | Purpose |
|--------|---------|
| `example_single.tcl`, `example_single.py` | Single-phase IMPES, recirculating well, contaminant transport. The introductory test. |
| `example_richards.tcl` | Variably-saturated Richards solver, baseline configuration. |
| `forsyth2.tcl`, `forsyth5.tcl` | Forsyth Benchmark Problems 2 and 5 (canonical Richards verification). |
| `llnl.tcl`, `llnl-perm.tcl` | LLNL aquifer with heterogeneous permeability and a `.pfsol` solid. |
| `richards.plinear.tcl` | Piecewise-linear constitutive relations. |
| `impes.simple.tcl`, `impes.internalbc.tcl`, `impes.plinear.tcl` | IMPES variants. |
| `well_00.tcl`, `well_01.tcl` | Different well boundary conditions. |
| `bc.00.tcl` | Boundary-condition combinatorics. |
| `pftest.tcl` | Regression check helpers. |
| `test_X.tcl`, `test_XPlusYPlusZ.tcl`, `test_X3Y2PlusSinXYPlus1.tcl`, `test_XYZTPlus1.tcl` | Analytic test cases. |
| `cond.tcl` | Permeability conditioning example. |

A useful first exercise: copy `example_richards.tcl` into a scratch
directory, run it serially with `tclsh example_richards.tcl`, then change
the topology to `2 2 1` and rerun (you must `pfdist` any PFB inputs first).

---

## Step 7: Common Solver keys

The Richards solver exposes a large key namespace. Highlights:

```tcl
# Time stepping
pfset TimingInfo.BaseUnit        1.0
pfset TimingInfo.StartCount      0
pfset TimingInfo.StartTime       0.0
pfset TimingInfo.StopTime        100.0
pfset TimingInfo.DumpInterval    -1     ;# -1 = every step
pfset TimeStep.Type              Constant
pfset TimeStep.Value             1.0

# Newton-Krylov nonlinear solver (KINSOL)
pfset Solver.MaxIter                  100
pfset Solver.Nonlinear.MaxIter        20
pfset Solver.Nonlinear.ResidualTol    1e-6
pfset Solver.Nonlinear.EtaChoice      EtaConstant
pfset Solver.Nonlinear.EtaValue       1e-3
pfset Solver.Nonlinear.UseJacobian    True
pfset Solver.Nonlinear.DerivativeEpsilon 1e-12

# Linear solver and preconditioner (Hypre)
pfset Solver.Linear.KrylovDimension       20
pfset Solver.Linear.MaxRestarts            8
pfset Solver.Linear.Preconditioner         PFMG    ;# or SMG, MGSemi
pfset Solver.Linear.Preconditioner.PFMG.MaxIter            1
pfset Solver.Linear.Preconditioner.PFMG.NumPreRelax        1
pfset Solver.Linear.Preconditioner.PFMG.NumPostRelax       1

# Output controls
pfset Solver.PrintSubsurfData    True
pfset Solver.PrintMask           True
pfset Solver.PrintPressure       True
pfset Solver.PrintSaturation     True
pfset Solver.PrintVelocities     False
pfset Solver.PrintEvapTrans      False
pfset Solver.WriteSiloPressure   False
pfset Solver.WriteSiloSaturation False
pfset Solver.PrintInitialConditions True   ;# 3.14.1+ key

# Spinup helpers
pfset Solver.Spinup                          True
pfset Solver.ResetSurfacePressure            True
pfset Solver.ResetSurfacePressure.ThresholdPressure 10.0
```

The full reference is on Read the Docs at
https://parflow.readthedocs.io/en/latest/keys.html and is generated from
`pf-keys/definitions/`.

---

## Step 8: Run modes and dump intervals

| `TimingInfo.DumpInterval` | Behavior |
|---------------------------|----------|
| `-1` | Dump every solver step |
| Positive value | Dump only when simulation time is a multiple of this value |

For CLM-coupled runs, dump variables include `clm_output.<step>.c.pfb` files
holding all CLM 2D outputs in one record per timestep.

For restart, set:

```tcl
pfset ICPressure.Type                NCFile
pfset Geom.domain.ICPressure.FileName  initial_condition.nc
pfset Geom.domain.ICPressure.TimeStep  -1   ;# last step in the file (3.14.1+)
```

or read a PFB pressure field from a previous run.

---

## Common pitfalls

| Symptom | Cause | Fix |
|---------|-------|-----|
| `cannot open file slopex.pfb.dist.0` on rank 0 | Forgot `pfdist` | Add `pfdist slopex.pfb` (TCL) or `run.dist("slopex.pfb")` (Python) |
| Output values are zero everywhere | Wrong process topology vs. domain decomp | Check `P*Q*R` matches MPI rank count and topology divides `NX,NY,NZ` |
| Newton solver diverges immediately | Initial pressure outside physical range | Start near hydrostatic; lower `TimeStep.Value`; enable `Solver.Spinup` |
| Mass balance drifts every step | Mixing `OverlandFlow` BC with `TerrainFollowingGrid.SlopeUpwindFormulation Upwind` | Use matching pair: `OverlandFlow` + `Original`, or `OverlandKinematic`/`OverlandDiffusive` + `Upwind`/`UpwindSine` |
| CLM not called even though `Solver.LSM CLM` | Executable not built with `PARFLOW_HAVE_CLM=ON` | Reconfigure CMake and rebuild |
| Extra `*.pfb` files cluttering working directory | `Solver.PrintInitialConditions True` writing repeat IC outputs on restart | Set `Solver.PrintInitialConditions False` for restart runs (3.14.1+) |
| `pfundist` does not undist new files | Old TCL undist script bug | Update to 3.14.1+; bug is fixed |

---

## Where to next

- Repo and module map: `architecture.md`
- The equations being solved and which solver options to pick: `physics-and-numerics.md`
- Add CLM for the land-surface budget: `coupling-with-clm.md`
- Read pfb / Silo / NetCDF output: `output-formats.md`
- Performance tuning, GPU, OpenMP: `gpu-and-performance.md`
