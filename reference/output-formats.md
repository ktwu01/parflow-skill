# ParFlow Output Formats

ParFlow writes most simulation state and fluxes as ParFlow Binary (PFB)
files; optionally as Silo, NetCDF (via PDI), or scattered binary (PFSB) for
sparse data. This page is the reference for reading, converting, and
visualizing those outputs.

---

## ParFlow Binary (.pfb)

PFB is a structured 3D big-endian XDR file with subgrid metadata. One file
per dump per variable. Files are named:

```
<runname>.out.<varname>.<step>.pfb
```

with `<step>` zero-padded to 5 digits, e.g. `my_run.out.press.00042.pfb`.

### Format

```
LINE: <double X>  <double Y>  <double Z>           # global lower-left corner
LINE: <int NX>    <int NY>    <int NZ>             # global cell counts
LINE: <double DX> <double DY> <double DZ>          # cell sizes
LINE: <int num_subgrids>
FOR subgrid = 0 TO num_subgrids-1
BEGIN
    <int ix> <int iy> <int iz>                     # subgrid lower index
    <int nx> <int ny> <int nz>                     # subgrid extents
    <int rx> <int ry> <int rz>                     # refinement (always 0 today)
    FOR k = iz TO iz + nz - 1
        FOR j = iy TO iy + ny - 1
            FOR i = ix TO ix + nx - 1
                <double data_ijk>
END
```

All values are big-endian. Doubles are IEEE 8-byte. Integers are XDR
4-byte signed.

### Common output variables

| Variable name | Meaning | Source key |
|---------------|---------|------------|
| `press` | Pressure-head (subsurface) | `Solver.PrintPressure` |
| `satur` | Saturation | `Solver.PrintSaturation` |
| `velx`, `vely`, `velz` | Darcy velocity components | `Solver.PrintVelocities` |
| `evaptrans` | Evapotranspiration flux | `Solver.PrintEvapTrans` |
| `evaptranssum` | Time-integrated ET | `Solver.PrintEvapTransSum` |
| `overlandsum` | Time-integrated overland flux | `Solver.PrintOverlandSum` |
| `overland_bc_flux` | Overland boundary condition flux | `Solver.PrintOverlandBCFlux` |
| `mannings` | Manning roughness | `Solver.PrintMannings` |
| `slope_x`, `slope_y` | Topographic slopes | `Solver.PrintSlopes` |
| `mask` | Active domain mask | `Solver.PrintMask` |
| `dz_mult` | Variable dz multiplier | `Solver.PrintDZMultiplier` |
| `specific_storage` | Specific storage | `Solver.PrintSpecificStorage` |
| `subsurface_data` | Subsurface property bundle | `Solver.PrintSubsurfData` |
| `top_z_index`, `top_patch` | Top-of-domain indices | `Solver.PrintTop` (3.12.0+) |

### Reading PFB

Python (modern):

```python
from parflow.tools.io import read_pfb, write_pfb
data = read_pfb("my_run.out.press.00042.pfb")     # numpy array (NZ, NY, NX)
print(data.shape, data.dtype)
write_pfb("modified.pfb", data, dx=1.0, dy=1.0, dz=0.5)
```

TCL:

```tcl
set p [pfload my_run.out.press.00042.pfb]
pfsave $p -sa my_run.out.press.00042.sa     ;# convert to ASCII
```

C:

```c
#include "databox.h"
Databox *db = ReadDatabox("my_run.out.press.00042.pfb");
double  *data = DataboxCoeffs(db);
```

### Distributed PFBs

A parallel ParFlow run writes per-process PFB chunks named
`<file>.dist.<rank>` (or just `<file>` with the embedded subgrid header
distinguishing chunks, depending on driver). After the run, gather them
with `pfundist`:

```tcl
pfundist my_run
```

```python
run.undist()
```

Always undist before sharing files or comparing across machines with
different process topologies.

---

## CLM Single Output PFB (.c.pfb)

When `Solver.LSM CLM` and `Solver.CLM.SingleFile True`, CLM stacks all 2D
output variables into a single 3D `.c.pfb` per timestep:

```
<runname>.out.clm_output.<step>.c.pfb
```

The third dimension indexes the CLM variable (latent heat, sensible heat,
ground heat flux, snow water equivalent, soil moisture by layer, etc.) in
the order documented in `pfsimulator/clm/clm.F90`.

Read these the same way as regular PFBs; slice the third axis to get a
specific CLM variable.

---

## ParFlow Scattered Binary (.pfsb)

For sparse data (often concentration in cells where contaminants are
non-zero), ParFlow uses the PFSB format. Naming:

```
<runname>.out.concen.<phase>.<contaminant>.<step>.pfsb
```

Layout: same outer header as PFB but each subgrid block contains only the
non-zero entries with explicit `(i, j, k)` indices.

Read with `read_pfsb` from the Python pftools (3.14.1+).

---

## ParFlow Solid Geometry (.pfsol)

Solid geometry files describe a 3D domain bounded by triangulated surfaces
with patch labels. Used for non-box domains (real watersheds with
topography). Naming: any `.pfsol`.

Two helper utilities in `pftools/`:

```bash
# Build a 3D PFSOL from a 2D mask
pfmask-to-pfsol \
    --mask top_mask.asc \
    --vtk  domain.vtk \
    --pfsol domain.pfsol \
    --bottom-patch-label 2 \
    --side-patch-label 3 \
    --z-top 200.0 --z-bottom 0.0 \
    --dx 1000.0 --dy 1000.0

# Convert PFSOL to VTK for ParaView
pfsol-to-vtk domain.pfsol domain.vtk
```

The `--mask-top`, `--mask-bottom`, `--mask-left`, `--mask-right`,
`--mask-front`, `--mask-back` form lets each side carry its own patch
labeling.

---

## Silo

Silo is the LLNL VisIt-native binary format. Enable with
`PARFLOW_ENABLE_SILO=TRUE` at CMake time and `Solver.WriteSilo*` keys at
runtime:

```tcl
pfset Solver.WriteSiloPressure       True
pfset Solver.WriteSiloSaturation     True
pfset Solver.WriteSiloMask           True
pfset Solver.WriteSiloVelocities     True
pfset Solver.WriteSiloOverlandSum    True
pfset Solver.WriteSiloTop            True   ;# 3.12.0+
```

Each variable lands in `<runname>.out.<varname>.<step>.silo`. Open the
top-level `.silo` file in VisIt to load all timesteps as a database.

PMPIO Silo (parallel multi-block) is also available for very large runs:
`Solver.WriteSiloPMPIOPressure`, etc.

---

## NetCDF

NetCDF output requires HDF5 and is enabled with `PARFLOW_ENABLE_NETCDF=TRUE`.
Use the `Solver.WriteNetCDF*` keys to select variables. Each NetCDF file
holds one or more variables across one or more timesteps.

For input:

```tcl
pfset ICPressure.Type                NCFile
pfset Geom.domain.ICPressure.FileName  initial_condition.nc
pfset Geom.domain.ICPressure.TimeStep  -1   ;# 3.14.1+: Python-style indexing
```

`TimeStep -1` reads the last timestep of the file. Negative indexing
generally works.

---

## PDI (Parallel Data Interface)

PDI decouples I/O from the simulator. ParFlow declares its data buffers and
named events; PDI's YAML configuration file routes those buffers through
plugins (HDF5, NetCDF, Python, in-situ).

Build with `PDI_ROOT=/path/to/pdi/install`. At runtime copy
`pfsimulator/third_party/pdi/conf.yml` into your working directory, then
enable per-output keys:

```tcl
# Richards solver
pfset Solver.WritePDISubsurfData      True
pfset Solver.WritePDIPressure         True
pfset Solver.WritePDISaturation       True
pfset Solver.WritePDIVelocities       True
pfset Solver.WritePDIMannings         True
pfset Solver.WritePDISlopes           True
pfset Solver.WritePDISpecificStorage  True
pfset Solver.WritePDIMask             True
pfset Solver.WritePDIDZMultiplier     True
pfset Solver.WritePDIEvapTransSum     True
pfset Solver.WritePDIEvapTrans        True
pfset Solver.WritePDIOverlandSum      True
pfset Solver.WritePDIOverlandBCFlux   True
```

Output is per-process HDF5 by default. The filename includes the rank.
Verify against the corresponding PFB output:

```bash
python pftools/python/parflow/cli/compare_pdi_pfb.py my_run.press
```

The PDI README notes future enhancements include in-situ data processing,
removing disk I/O entirely for analysis pipelines. See `README-PDI.md` and
`pfsimulator/third_party/pdi/README.md`.

---

## ASCII (.sa) and other ASCII forms

`pfb -> sa` (simple ASCII) conversion via:

```tcl
pfsave $handle -sa output.sa
```

or via the standalone `pfbtosa` C utility. Use only for very small files;
ASCII is much slower and bulkier than PFB.

---

## Visualization tools

| Tool | Best for | Notes |
|------|----------|-------|
| **VisIt** | Native Silo loading, large 3D rendering | https://visit-dav.github.io/visit-website/ |
| **ParaView** | VTK rendering, scripting | Convert PFSOL with `pfsol-to-vtk`; pfb requires Python plugin |
| **Python pftools** | Programmatic analysis, automation | `read_pfb`, `read_vegm`, `read_pfsb` |
| **HydroFrame tools** | Workflow automation, NLDAS subsetting | `subsettools` and `hf_hydrodata` Python packages from https://hydroframe.org |
| **xparflow** | Legacy TCL/Tk GUI viewer | Lives in `pftools/xparflow.tcl` |

The `pftools/python/parflow/cli/` directory contains command-line scripts:

```bash
parflow-cli pfbtosilo input.pfb output.silo
parflow-cli compare_pdi_pfb my_run.press
```

---

## HydroFrame ecosystem

[HydroFrame](https://hydroframe.org) is a national framework for hydrologic
discovery built around ParFlow. It hosts continental-scale ParFlow setups
(CONUS1, CONUS2), pre-staged forcing (NLDAS-2), and Python tooling:

| Package | What it does |
|---------|--------------|
| `subsettools` | Carve a regional ParFlow setup out of a CONUS run |
| `hf_hydrodata` | Programmatic access to HydroFrame's curated datasets |
| `parflow-cli` | Convenience wrappers around pftools |

Install:

```bash
pip install hf_hydrodata subsettools pftools
```

Use HydroFrame when you want to bootstrap a real-world watershed simulation
from existing CONUS data rather than building geometry, forcing, and
parameters from scratch.

---

## Where to next

- Compose the input deck that produces these outputs: `running-simulations.md`
- See the equations whose state these files represent: `physics-and-numerics.md`
- CLM-specific output details: `coupling-with-clm.md`
- Diagnose missing or wrong-shape outputs: `debugging.md`
