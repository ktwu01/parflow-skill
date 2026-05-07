# Coupling ParFlow with CLM

ParFlow ships an embedded copy of the Common Land Model (CLM) under
`pfsimulator/clm/`. When enabled, CLM is called from inside the Richards
nonlinear time loop on every solver step, providing canopy radiation, snow,
soil thermal, evapotranspiration, and (optionally) biogeochemistry. The
ParFlow-CLM coupling is documented in Maxwell and Miller 2005 (J. Hydromet)
and Kollet and Maxwell 2008 (Water Resources Research).

This page assumes you have a working ParFlow installation. See
`getting-started.md` for the build.

---

## Step 1: Build with CLM

CLM is opt-in at CMake time:

```bash
cmake .. \
    -DCMAKE_INSTALL_PREFIX=${PARFLOW_DIR} \
    -DPARFLOW_AMPS_LAYER=mpi1 \
    -DPARFLOW_HAVE_CLM=ON \
    -DPARFLOW_ENABLE_HYPRE=TRUE \
    -DPARFLOW_ENABLE_TIMING=TRUE \
    -DCMAKE_BUILD_TYPE=Release
make -j 8
make install
```

A separate ParFlow-CLM-only build is also supported (3.13.0+) for use cases
where you want CLM physics without the full ParFlow flow solver. See the
release notes for the build flag combination.

Verify CLM is in the binary:

```bash
${PARFLOW_DIR}/bin/parflow -v        # version string mentions CLM if compiled
nm ${PARFLOW_DIR}/bin/parflow | grep -i clm | head
```

---

## Step 2: Enable CLM in the input deck

Two keys flip CLM on:

```tcl
pfset Solver           Richards    ;# CLM requires the Richards solver
pfset Solver.LSM       CLM         ;# call CLM from inside the time loop
```

The default for `Solver.LSM` is `none`. Forgetting to set it is the most
common reason "ParFlow with CLM" runs without ever calling CLM.

---

## Step 3: Provide the CLM input files

CLM reads three text files from the working directory each run:

| File | Content | Required |
|------|---------|----------|
| `drv_clmin.dat` | CLM run control: dates, timestep, output controls, file paths | Yes |
| `drv_vegm.dat` | Per-cell vegetation map: lat/lon, elevation, land use class fractions | Yes |
| `drv_vegp.dat` | Vegetation type parameter table (LAI, SAI, root distribution, optical properties) | Yes |

A typical `drv_clmin.dat` skeleton:

```
&clm_inparm
clm_ic        = 1               ! 1 = cold start, 2 = restart
startcode     = 1               ! 1 = file-defined, 2 = restart
sda           = 0               ! soil data flag
clm_dump_files= 1               ! 1 = write CLM-specific outputs
clm_dump_interval = 24          ! hours between CLM output dumps
clm_1d_out    = 0
clm_bin_out_dir = "clm_output"
clm_metf      = 1               ! met forcing flag
metf1d        = "narr_1hr.txt"  ! single-point met forcing
sub_byr       = 1               ! year subdirectory
sub_bmo       = 1
sub_bda       = 1
sub_bsec      = 0
sub_eyr       = 1
sub_emo       = 1
sub_eda       = 31
sub_esec      = 86400
clmstep       = 3600            ! CLM internal timestep (s)
/
```

The full key reference is in the ParFlow user manual `models.rst` and in
`pf-keys/definitions/`. The `Solver.CLM.*` keys (set in the ParFlow input
deck) override or augment values from `drv_clmin.dat`.

Common ParFlow-side CLM keys:

```tcl
pfset Solver.CLM.MetForcing             3D     ;# 1D, 2D, 3D forcing
pfset Solver.CLM.MetFileName            "NLDAS"
pfset Solver.CLM.MetFilePath            "./NLDAS/"
pfset Solver.CLM.MetFileNT              24
pfset Solver.CLM.IstepStart             1

pfset Solver.CLM.Print1dOut             False
pfset Solver.CLM.SingleFile             True
pfset Solver.CLM.WriteLogs              False
pfset Solver.CLM.WriteLastRST           True
pfset Solver.CLM.DailyRST               True
pfset Solver.CLM.BinaryOutDir           False
pfset Solver.CLM.RootZoneNZ             10
pfset Solver.CLM.SoiLayer               4

# Irrigation (off by default)
pfset Solver.CLM.IrrigationType         Drip   ;# Spray, Drip, Instant, none
pfset Solver.CLM.IrrigationCycle        Constant
pfset Solver.CLM.IrrigationRate         5.0
pfset Solver.CLM.IrrigationStartTime    7
pfset Solver.CLM.IrrigationStopTime     11
pfset Solver.CLM.IrrigationThreshold    0.5

# Root-zone water-stress formulation (Ferguson et al EES 2016, 3.14.1+)
pfset Solver.CLM.RZWaterStress          0       ;# 0 = top-layer only (default), 1 = per-layer
```

`Solver.CLM.RZWaterStress 0` (default) limits transpiration only when the
top soil layer drops below wilting point, preserving backward compatibility.
Setting `1` activates per-layer wilting-point limitation following Ferguson
2016.

---

## Step 4: Atmospheric forcing

CLM consumes seven meteorological variables every timestep:

| Variable | Units |
|----------|-------|
| Downward shortwave radiation | W/m^2 |
| Downward longwave radiation | W/m^2 |
| Precipitation rate | mm/s |
| Air temperature | K |
| Specific humidity | kg/kg |
| Surface pressure | Pa |
| Wind speed (U and V components) | m/s |

Forcing modes (`Solver.CLM.MetForcing`):

| Mode | Geometry | File format |
|------|----------|-------------|
| `1D` | Single-point time series | Plain text in `drv_clmin.dat` referenced file |
| `2D` | Spatially varying, single timestep per file | Per-variable PFB |
| `3D` | Spatially and temporally varying | Per-variable PFB stacks |

NLDAS-2 forcing at 0.125 degree resolution is the canonical CONUS forcing
dataset. The HydroFrame project (https://hydroframe.org) provides curated
NLDAS subsets via their `subsettools` Python package.

---

## Step 5: Vegetation maps and parameters

`drv_vegm.dat` is a whitespace-delimited table with one row per surface grid
cell. Columns:

```
x  y  lat  lon  sand  clay  color  type1_frac  type2_frac ... type18_frac
```

Where `type1` through `type18` are the IGBP/USGS land cover classes. Each
cell's class fractions must sum to 1. The Python pftools include a
`read_vegm` helper (whose performance was improved in 3.13.0).

`drv_vegp.dat` is a text table of per-class parameters: leaf area index by
month, optical properties, root distribution, stem area, etc. The default
file ships with the source under the test cases directory and rarely needs
editing for new domains.

---

## Step 6: Outputs

CLM writes its outputs into the working directory as PFB files when
`Solver.CLM.SingleFile True` and `BinaryOutDir False`:

```
<runname>.out.clm_output.<step>.c.pfb
```

The `.c.pfb` suffix marks a CLM single-output PFB containing all 2D CLM
state and flux variables stacked into a single 3D array (see
`output-formats.md`). Each layer corresponds to a different CLM variable in
the order documented in `clm.F90`.

PDI output is also supported for CLM via `Solver.WritePDIQflx`,
`Solver.WritePDIIrrigation`, etc.

---

## Step 7: Run

```bash
# In the working directory with drv_clmin.dat, drv_vegm.dat, drv_vegp.dat,
# and the forcing files in place:
tclsh my_clm_run.tcl 2 2 1
```

CLM runs serially on each subdomain that owns the surface (typically
`Process.Topology.R = 1`). The output files include CLM-specific writes plus
the usual ParFlow pressure, saturation, and (optionally) velocity files.

---

## Common ParFlow-CLM pitfalls

| Symptom | Cause | Fix |
|---------|-------|-----|
| Runs to completion, no CLM output | `Solver.LSM` not set, or `PARFLOW_HAVE_CLM=ON` not in CMake | Verify both; rebuild if needed |
| `cannot open drv_clmin.dat` | File not in working directory | Copy from a sample CLM run; ensure spelling matches |
| `vegm` parsing error | Class fractions do not sum to 1, or column count wrong | Validate with `parflow.tools.io.read_vegm`; fix the source file |
| Snowpack never accumulates | Wrong forcing units (precipitation in mm/h not mm/s) | Check forcing file units and CLM's expected `mm/s` |
| `LH` (latent heat) is zero year-round | Wrong root-zone configuration; or `RZWaterStress 1` with top layer always dry | Try `Solver.CLM.RZWaterStress 0`; check soil moisture initial conditions |
| Snow albedo looks wrong on deep snow | Pre-3.12.0 deep-snow age bug | Update to 3.12.0+ (snow age fix for deep snow) |
| Bare soil on vegetated surfaces not beta-limited | Pre-3.12.0 bug in `clm_thermal.F90` | Update to 3.12.0+ |
| `Process.Topology.R != 1` with CLM | CLM requires R = 1 (no z decomposition for surface) | Use only X-Y decomposition |
| SAMRAI subgrids do not match WRF/CLM expectations | CLM/WRF require single subgrid per processor and matching X-Y decomposition | Use the standard ParFlow grid, not SAMRAI |

---

## Where to next

- Solver and overland-flow background: `physics-and-numerics.md`
- Compose the ParFlow side of the deck: `running-simulations.md`
- Read the CLM `.c.pfb` output: `output-formats.md`
- Diagnose CLM water balance violations: `debugging.md`
