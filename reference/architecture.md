# ParFlow Architecture

ParFlow is roughly 190 source files of mostly C with C++ infrastructure, a
Fortran 90 embedded CLM, a TCL and Python pre/post-processing layer, and a
NUOPC cap for coupling. This page is the map you need before editing any of
it.

---

## Top-level repository layout

```
parflow/
|-- CMakeLists.txt
|-- bin/                    <- developer scripts (pfformat, docker-build.sh)
|-- cmake/                  <- recipes per platform, FindXxx.cmake modules
|-- docker/                 <- container build assets
|-- docs/
|   |-- user_manual/        <- Sphinx source (parflow.readthedocs.io)
|   |-- design_documents/
|   |-- doxygen/            <- code-level docs
|-- examples/               <- standalone TCL + Python example decks
|-- pf-keys/                <- key definitions and Python/Sphinx generators
|-- pfnuopc/                <- NUOPC cap (ESMF coupling)
|-- pfsimulator/            <- the actual simulator
|-- pftools/                <- pre/post-processing
|-- performance_tests/      <- benchmark cases
|-- test/                   <- regression suite (run by `make check`)
|-- misc/
|-- LICENSE.txt             <- LGPL v2.1
|-- VERSION
```

The two parts that matter most for daily use are `pfsimulator/` (compute
nodes) and `pftools/` (login node).

---

## pfsimulator/

```
pfsimulator/
|-- amps/                   <- "Another Message Passing System"
|   |-- mpi1/               <- standard MPI implementation
|   |-- oas3/               <- OASIS3 coupler implementation
|   |-- seq/                <- serial (no comms) implementation
|   |-- common/             <- shared API
|-- clm/                    <- embedded Common Land Model (Fortran 90)
|   |-- clm.F90, clm_main.F90, clm_thermal.F90, clm_hydro_*.F90, ...
|-- kinsol/                 <- ParFlow's embedded copy of KINSOL
|-- parflow_exe/            <- main() for the standalone parflow executable
|-- parflow_lib/            <- the simulator as a library; most C/C++ code
|-- third_party/
    |-- pdi/                <- PDI configuration (conf.yml, plugin glue)
```

### AMPS (Another Message Passing System)

Predates the MPI standard. Provides a thin abstraction so ParFlow could be
ported to vendor message passing libraries before MPI was ubiquitous. Today
its main job is to support coupling layers like OASIS3 alongside standard MPI.
The CMake variable `PARFLOW_AMPS_LAYER` selects which implementation under
`pfsimulator/amps/` is compiled.

| `PARFLOW_AMPS_LAYER` value | Implementation |
|---------------------------|----------------|
| `mpi1` | Standard MPI; the default for production |
| `oas3` | OASIS3 / OASIS3-MCT coupling (atmosphere coupling) |
| `seq` | Serial (no parallel runtime) |

You will rarely need to touch this code, but if you add a new collective or
sided communication primitive, it goes through AMPS, not directly to MPI.

### KINSOL

The Newton-Krylov nonlinear solver used by the Richards solver. ParFlow ships
an embedded copy under `pfsimulator/kinsol/` to avoid a hard external
dependency. To use the modern KINSOL from SUNDIALS, configure with
`-DSUNDIALS_ROOT=<install>`.

### CLM module

The Common Land Model is a fully-integrated module, not a coupled external
program. CLM is called from inside the Richards nonlinear solver time loop
when `Solver.LSM CLM` is set. CLM itself was modified for parallelism (I/O
and physics) and for being driven by ParFlow soil columns. Source lives in
`pfsimulator/clm/` and is Fortran 90. See `coupling-with-clm.md`.

### parflow_lib (the simulator library)

This is where most physics, numerics, and infrastructure live. ParFlow uses
a "module-as-object" pattern in C: each module is a struct holding function
pointers (the public interface) and instance data. There are constructor and
destructor functions and per-class methods (e.g. `LinearSolver`,
`NonlinearSolver`, `Geometry`, `Discretization`).

The pattern:

```c
typedef struct {
  // public data + function pointers
} PublicXtype;

typedef struct {
  // instance data
} InstanceXtype;

PFModule *XtypeNewPublicXtype(...);
void      XtypeFreePublicXtype(PFModule *m);
void      Xtype(PFModule *m, ... arguments ...);
```

The pattern feels heavy in C but mirrors C++ classes; ParFlow predates
widespread C++ availability on HPC systems. The project is now incrementally
moving to C++ (`PARFLOW_BUILD_WITH_CPP=TRUE`).

### parflow_exe

A thin `main()` that reads the input database, instantiates the relevant
modules, and drives the time loop. Most users never edit this file.

---

## pftools/

`pftools/` is the pre/post-processing toolchain. It comes in two flavors that
share the same `databox.c`/`grid.c` lower layer.

### TCL pftools

Loaded with `package require parflow` inside a `.tcl` script. Provides:

- `pfset KEY VALUE` to set keys in the input database
- `pfrun NAME` to write the `<NAME>.pfidb` database file and launch the
  parflow executable across the configured process topology
- `pfdist FILE` and `pfundist FILE` to scatter and gather PFB files
- `pfload FILE`, `pfsave HANDLE FILE` for in-script PFB read/write
- `pfcomputetop`, `pfcomputebottom`, `pfcomputedomain` for SAMRAI grids
- `pftestFile` for regression testing (used by the test suite)

### Python pftools

`pip install pftools` (or built from `pftools/python/` during CMake). The
modern interface is the `Run` class:

```python
from parflow import Run
run = Run("default_single", __file__)
run.Process.Topology.P = 1
run.ComputationalGrid.NX = 18
# ... key/value assignments ...
run.run(working_directory="out/")
```

The Python interface lets you set ParFlow keys as Python attributes in a
dotted hierarchy (`run.Geom.domain.Lower.X = -10.0`). Under the hood it
writes the same `<runname>.pfidb` file the TCL interface does.

Python pftools also exposes:

- `from parflow.tools.fs import mkdir, get_absolute_path`
- `from parflow.tools.compare import pf_test_file, pf_test_file_with_abs`
- `from parflow.tools.io import read_pfb, read_vegm, read_pfsb, write_pfb`
- `from parflow.tools.hydrology import overland_flow_kinematic, water_balance`

### Standalone utilities (C and C++)

Under `pftools/` directly:

- `pfmask-to-pfsol` builds a 3D PFSOL solid from a 2D mask
- `pfsol-to-vtk` converts PFSOL to VTK for ParaView
- `pfmaskdownsize` shrinks a mask file
- `pfbtosa`, `pfbtosilo`, `pfbtovis` are PFB conversion helpers

---

## pf-keys/

Source of truth for the input key catalog. Each YAML file under
`pf-keys/definitions/` defines one keys family (Solver keys, Geom keys, BC
keys, Patch keys, etc.). The generators under `pf-keys/generators/` produce:

1. The Python class hierarchy that backs `parflow.tools.run.Run` so attribute
   access maps to the right key string.
2. The RST documentation tables that appear in the user manual on Read the
   Docs.

When you add a new key, edit the YAML in `pf-keys/definitions/` and rerun
`make ParFlowKeyDoc` (with `-DPARFLOW_ENABLE_KEYS_DOC=ON`).

---

## pfnuopc/

The NUOPC (National Unified Operational Prediction Capability) cap. NUOPC
sits on top of ESMF (Earth System Modeling Framework) and lets ParFlow act
as a component in a coupled atmosphere/ocean/land/ice application. Build
with `-DPARFLOW_ENABLE_NUOPC=ON`.

```
pfnuopc/
|-- CMakeLists.txt
|-- esmxBuild.yaml          <- ESMX driver build configuration
|-- include/
|-- src/                    <- the cap implementation (Fortran)
|-- cmake/
```

---

## examples/

Self-contained TCL and Python example decks that exercise different solver
modes:

| Script | What it demonstrates |
|--------|----------------------|
| `example_single.tcl` / `example_single.py` | The classic "snoopy" recirculating well in a single-phase IMPES domain |
| `example_richards.tcl` | Variably-saturated Richards equation |
| `forsyth2.tcl`, `forsyth5.tcl` | Forsyth benchmark problems for Richards solver |
| `llnl.tcl`, `llnl-perm.tcl` | LLNL benchmark with heterogeneous permeability |
| `richards.plinear.tcl` | Piecewise-linear Richards relations |
| `impes.simple.tcl`, `impes.internalbc.tcl`, `impes.plinear.tcl` | IMPES variants |
| `well_00.tcl`, `well_01.tcl` | Well boundary conditions |
| `bc.00.tcl` | Boundary condition test |
| `pftest.tcl` | Helper for regression checks |
| `cond.tcl`, `test_*.tcl` | Conditioning and analytic tests |

The `*.pfsol` files (`fors2_hf.pfsol`, `llnl.pfsol`) are PFSOL solid
geometry files that the scripts load.

---

## performance_tests/

Standalone benchmarks for scaling and regression tracking. Currently
contains the `inactive_active_time` test. Run these on a representative HPC
allocation when evaluating performance regressions.

---

## test/

Regression suite invoked by `make check` (which calls `ctest`). Organized by
solver mode (`test/tcl/`, `test/python/`, `test/correct_output/`). Adding a
new feature requires adding a matching test or extending an existing one.

---

## docker/

The official Dockerfile builds an Ubuntu image with ParFlow installed plus
TCL and Python. The `Dockerfile_CUDA` variant uses an NVIDIA CUDA base image
and builds with `PARFLOW_ACCELERATOR_BACKEND=cuda`. The
`docker/parflow-runner.sh` entrypoint dispatches by file extension: `.tcl`
calls `tclsh`, `.py` calls `pfpython`.

---

## docs/

Sphinx source for the user manual is under `docs/user_manual/`:

| File | Content |
|------|---------|
| `intro.rst` | Project overview, citations |
| `start.rst` | Getting started, solver overview (IMPES vs Richards vs CLM) |
| `pfsystem.rst` | The ParFlow system: input scripts, AMPS, modules |
| `models.rst` | Model equations: steady-state saturated, Richards, terrain-following grid, overland flow, multi-phase, transport, water balance |
| `files.rst` | File formats: pfb, c.pfb, pfsb, .pfsol, .silo, NetCDF |
| `keys.rst` | The full key reference (auto-generated from `pf-keys/`) |
| `pftools.rst` | TCL pftools reference |
| `python/` | Python pftools reference |
| `bib.rst`, `refs.bib` | Citations |

`make html` (run from `docs/user_manual/`) builds the HTML docs locally.
`make latexpdf` builds the PDF; this currently fails on some LaTeX
distributions and ReadTheDocs hosts the canonical PDF.

---

## The ParFlow Input Database (pfidb)

When the script calls `pfrun`, pftools serializes every set key into a
`<runname>.pfidb` text file. Format is one `KEY VALUE` pair per line. The C
executable reads this file at startup, validates required keys, and
configures every module. Adding a new module means adding the keys it needs
to the database and reading them in the module's New/Init function.

The `.pfidb` file is the actual interface contract between pftools and the
simulator. Keep it readable; commit it alongside the script when reproducing
results.

---

## Where to next

- Set up your first real problem: `running-simulations.md`
- See exactly which equations the simulator solves: `physics-and-numerics.md`
- Add CLM coupling: `coupling-with-clm.md`
- Read or write the file formats: `output-formats.md`
- Submit a code change upstream: `contributing-pr.md`
