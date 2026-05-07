# Debugging ParFlow

A field guide to the most common ParFlow failure modes: build configuration,
runtime crashes, KINSOL non-convergence, mass-balance violations, and PDI
configuration issues.

---

## 1. Build and link errors

### `cmake` cannot find Hypre

```
CMake Error: HYPRE library not found.
```

Either Hypre is not installed, or `HYPRE_ROOT` does not point at a complete
install prefix. Verify:

```bash
ls $HYPRE_ROOT/lib/libHYPRE*           # libHYPRE.so or .a
ls $HYPRE_ROOT/include/HYPRE.h
```

Then reconfigure:

```bash
cd build
rm -rf CMakeCache.txt CMakeFiles
cmake .. -DHYPRE_ROOT=$HYPRE_ROOT ...   # other flags
```

### Hypre version mismatch at runtime

ParFlow 3.13.0 was tested against Hypre 2.26.0; 3.14.1 against 2.33.0. A
ParFlow build linking an unsupported Hypre may compile but fail at runtime
with messages like:

```
HYPRE_StructPFMGSetup: invalid argument
```

or silently wrong numerical results. Resolve by rebuilding ParFlow against
the recommended Hypre version, or by rebuilding Hypre at the version your
ParFlow expects.

### `cannot find -ltcl8.6`

Install the TCL development headers:

```bash
sudo apt-get install tcl-dev
brew install tcl-tk
```

If TCL is not in `/usr` or `/usr/local`, set `-DTCL_TCLSH=/path/to/tclsh8.6`
and `-DTCL_INCLUDE_PATH=/path/to/include`.

### `cannot find -lnetcdff`

NetCDF Fortran bindings are a separate package from the C library. On Ubuntu
install `libnetcdff-dev`. On macOS use `brew install netcdf-fortran`. On HPC
load the matching Fortran NetCDF module.

### Linker complains about Hypre or Silo symbols

Almost always a compiler suite mismatch. Hypre built with GCC linked against
ParFlow built with Intel produces undefined references like:

```
undefined reference to `__intel_sse2_strncpy'
```

Rebuild dependencies with the same compiler suite, or use Spack to manage
the entire stack.

### `undefined reference to MPI_*` in serial build

You requested `PARFLOW_AMPS_LAYER=mpi1` without a working MPI install. Switch
to `seq`:

```bash
cmake .. -DPARFLOW_AMPS_LAYER=seq ...
```

or install MPI.

### Apple Clang miscompilation on macOS

Clang occasionally produces incorrect numerical results in ParFlow runs.
Use GCC instead:

```bash
brew install gcc
CC=gcc-12 CXX=g++-12 FC=gfortran-12 cmake .. ...
```

Or use Spack to install GCC and ParFlow together:

```bash
spack install gcc@12.2.0
spack load gcc@12.2.0
spack compiler find
spack install parflow %gcc@12.2.0
```

### `make check` fails on first parallel test

Usually OpenMPI refusing to oversubscribe a small login node. Set:

```bash
export PARFLOW_MPIEXEC_EXTRA_FLAGS="--oversubscribe --mca mpi_yield_when_idle 1"
make check
```

### Doxygen build errors

Doxygen is optional. Either install Doxygen, drop
`-DPARFLOW_ENABLE_DOXYGEN=TRUE`, or skip `make doxygen`.

---

## 2. Runtime crashes

### `cannot open file <runname>.in.pfb` on rank 0

You forgot to distribute input PFBs:

```tcl
pfdist slopex.pfb
pfdist slopey.pfb
pfdist subsurface.pfb
```

```python
run.dist("slopex.pfb")
run.dist("slopey.pfb")
run.dist("subsurface.pfb")
```

Distribution writes per-process chunks (`<file>.dist.<rank>`) the simulator
reads at startup.

### `pfdist` succeeded but rank 1+ still cannot open

`Process.Topology` does not match the rank count, or the topology does not
divide the grid sizes. Check:

```tcl
# product P*Q*R must equal MPI launch -n
pfset Process.Topology.P 2
pfset Process.Topology.Q 2
pfset Process.Topology.R 1   ;# 1 for CLM
# NX, NY, NZ should be evenly divisible by P, Q, R
```

Pre-3.14.1 Python `run.dist()` had an off-by-one on uneven divisions. Update.

### Segfault very early in run

Common causes:

- Initial pressure outside physical range (e.g., positive-everywhere on a
  domain that should be unsaturated). Start near hydrostatic.
- Permeability or porosity is zero in active cells. Check
  `Geom.<name>.Perm.Value` and `Geom.<name>.Porosity.Value`.
- Mismatched `pfsol` patches and `Patch.*.BCPressure.Type` keys. Every patch
  declared in the geometry must have a BC; every BC patch must exist.

For deeper inspection, rebuild Debug:

```bash
cmake .. -DCMAKE_BUILD_TYPE=Debug ...
make
gdb --args parflow my_run
(gdb) run
(gdb) bt
```

### `ApplyMatrix` or KINSOL crash with NaN

Almost always a forcing or initial-condition problem feeding NaN into the
solver. Add `Solver.Drop` or `Solver.Spinup` to dampen the early steps:

```tcl
pfset Solver.Spinup                         True
pfset Solver.ResetSurfacePressure           True
pfset Solver.ResetSurfacePressure.ThresholdPressure 10.0
```

Note the Intel OneAPI fast-floating-point mode disables `isnan`. Either
disable fast-fp or use a build with `-fp-model precise`. Pre-3.13.0 the NaN
sentinel value was replaced with `FLT_MIN`; updating fixes some Intel
diagnostics.

### "Memory corruption" / double-free shutdown error

The `PressureFile` option (and similar file-name options) had a double-free
in shutdown logic in pre-3.13.0 versions. Update to 3.13.0+.

### Restart fails with "variable not in restart file"

You changed solver options between the original run and the restart, and a
new state variable is missing. Cold-start instead, or rerun the original
configuration to regenerate a compatible restart.

For 3.14.1+:

```tcl
pfset Solver.PrintInitialConditions  False    ;# avoid duplication on restart
```

was added precisely for restart hygiene.

### Run hangs on a CONUS-scale problem

For very large parallel runs:

- Confirm MPI is launched with the right `-n` (P*Q*R).
- Check that one of the ranks is not waiting on a missing file (search
  `ls -la <indir>/*.dist.<missing_rank>`).
- For OpenMPI, busy-loop spinning can mask real progress; set
  `PARFLOW_MPIEXEC_EXTRA_FLAGS="--mca mpi_yield_when_idle 1"`.

---

## 3. KINSOL nonlinear solver

### "KINSOL: max iterations reached"

The Newton solver ran out of iterations without converging. Try in order:

1. Lower the time step:
   ```tcl
   pfset TimeStep.Value 0.1
   ```
2. Loosen the residual tolerance temporarily to see what residual the run
   stalls at:
   ```tcl
   pfset Solver.Nonlinear.ResidualTol 1e-4
   ```
3. Switch eta strategy:
   ```tcl
   pfset Solver.Nonlinear.EtaChoice  Walker1
   ```
4. Enable analytic Jacobian (requires it be available for your boundary
   conditions):
   ```tcl
   pfset Solver.Nonlinear.UseJacobian True
   ```

If the solver converges with smaller time steps but not larger, the time
discretization is the bottleneck (Dirichlet boundary stiff with a large
hydraulic gradient). Use `TimeStep.Type Growth` to ramp adaptively.

### Solver converges but the answer looks wrong

Inspect:

- The mask file with `Solver.PrintMask True`. Active region must match
  intended.
- Slopes with `Solver.PrintSlopes True`. Sign convention: positive in
  +x/+y direction.
- Subsurface with `Solver.PrintSubsurfData True`.

A common subtle bug: 3.13.0 fixed an incorrect `Z_mult` divide-by-2 in the
Dirichlet boundary condition inside `nl_function_eval`. Update if your
domain has Dirichlet patches in Z.

---

## 4. CFL and timestep failures

ParFlow's overland-flow boundary condition has an effective CFL constraint
even though the implicit time integration tolerates large dt formally.
Symptoms:

- Spurious oscillations in `press` near the surface
- Mass balance drift growing every step
- `psi` (overland depth) values larger than 1 m on flat terrain

Mitigations:

```tcl
pfset TimeStep.Value           0.5     ;# halve the timestep
pfset Solver.Drop              1e-12   ;# avoid drop-tolerance amplification
pfset Solver.AbsTol            1e-9    ;# tighter absolute tolerance
```

For large precipitation events, switching from `OverlandFlow` to
`OverlandKinematic` with `SlopeUpwindFormulation Upwind` often resolves
oscillations on irregular domains.

---

## 5. Mass balance violations

ParFlow prints a periodic water-balance summary in the run log when
`Solver.WriteSiloOverlandSum`, `Solver.PrintEvapTransSum`, etc. are enabled.

A drift of more than ~1e-6 of total domain water indicates a real
conservation problem. Common causes:

| Cause | Fix |
|-------|-----|
| Mismatched overland BC and slope formulation | Use `OverlandFlow` + `Original`, or `OverlandKinematic`/`OverlandDiffusive` + `Upwind`/`UpwindSine` |
| Negative compressible storage under negative pressure (pre-3.14.1) | Update to 3.14.1+, which clamps storage to >= 0 |
| `_overland_flow_kinematic` Python pftools edge slopes wrong (pre-3.12.0) | Update to 3.12.0+ |
| EvapTrans sign convention reversed | EvapTrans is positive into the subsurface (3.13.0 docs clarification) |
| Bare-soil cells not beta-limited in CLM (pre-3.12.0) | Update to 3.12.0+ |

For diagnostics, use the `water_balance.c` C utility or:

```python
from parflow.tools.hydrology import water_balance
```

These tools recompute the full budget from output files independently of
the in-run summary.

---

## 6. Build with PDI but PDI does not write output

| Symptom | Fix |
|---------|-----|
| `Cannot open conf.yml` | Copy `pfsimulator/third_party/pdi/conf.yml` into the working directory |
| Output files missing | Confirm `Solver.WritePDIPressure True` (etc.) for each desired variable |
| HDF5 errors at runtime | Verify HDF5 was built with parallel support and PDI was built against the same HDF5 |
| Cannot compare PDI vs PFB | `python pftools/python/parflow/cli/compare_pdi_pfb.py my_run.press` |

See `output-formats.md` for the full PDI key list.

---

## 7. CLM problems

| Symptom | Cause | Fix |
|---------|-------|-----|
| CLM never called | `Solver.LSM` unset, or `PARFLOW_HAVE_CLM=ON` missing at build | Verify both |
| `cannot open drv_clmin.dat` | File missing from working directory | Copy from sample CLM run |
| `vegm` parsing error | Class fractions do not sum to 1 | Validate with `parflow.tools.io.read_vegm` |
| Snow does not accumulate | Forcing units wrong (mm/h instead of mm/s) | Convert to mm/s |
| LH (latent heat) zero year-round | Top soil layer dry; `RZWaterStress 1` blocking transpiration | Try `RZWaterStress 0` (default) |

See `coupling-with-clm.md` for the full CLM walkthrough.

---

## 8. GPU-specific problems

See `gpu-and-performance.md` for the GPU pitfalls table. Highlights:

- Pin `CMAKE_CUDA_ARCHITECTURES`.
- Use `Solver.Linear.Preconditioner MGSemi` and `UseJacobian True` for
  overland-flow runs on GPU (3.14.1+).
- Set `CUDAHOSTCXX=mpicxx` if `nvcc` cannot find MPI headers.
- Two GPU runs are not bit-identical due to atomic reordering.

---

## 9. Helpful diagnostics

### Inspect a PFB header

```python
from parflow.tools.io import read_pfb
import numpy as np
data = read_pfb("my_run.out.press.00010.pfb")
print(data.shape, data.dtype, np.nanmin(data), np.nanmax(data),
      np.isnan(data).any())
```

### Compare two runs

```python
from parflow.tools.compare import pf_test_file_with_abs
ok = pf_test_file_with_abs("a.pfb", "b.pfb",
                           "Max diff in press", sig_digits=4, abs_value=1e-12)
```

The CI uses 4 significant digits with absolute floor. If your custom run
fails at 4 sig digits but passes at 3, suspect floating-point reordering
(particularly on GPU).

### Walk the run log for KINSOL diagnostics

```bash
grep -E 'KINSOL|Newton|Linear iter|residual' my_run.log
```

### Verify Hypre version at runtime

```bash
ldd $PARFLOW_DIR/bin/parflow | grep -i hypre
strings $PARFLOW_DIR/bin/parflow | grep -i 'HYPRE_.*VERSION'
```

### Profile with timing

Build with `-DPARFLOW_ENABLE_TIMING=TRUE`. The end-of-run summary breaks
down wall time by routine. NetCDF I/O timing was added in 3.14.1.

---

## Where to next

- Build configuration recap: `getting-started.md`
- Numerical and algorithmic backstory: `physics-and-numerics.md`
- The PR review process: `contributing-pr.md`
- Output verification reference: `output-formats.md`
