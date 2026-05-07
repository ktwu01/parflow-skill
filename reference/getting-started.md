# Getting Started with ParFlow

This guide takes you from zero to a built `parflow` executable that passes
the regression suite. After this, see `running-simulations.md` to set up an
actual problem.

---

## Step 1: Understand what you are building

ParFlow has two main components, controlled by separate CMake flags:

| Component | CMake flag | Purpose |
|-----------|-----------|---------|
| Simulator (`pfsimulator/`) | `PARFLOW_ENABLE_SIMULATOR=TRUE` | The parallel C/C++ executable that runs on compute nodes |
| Tools (`pftools/`) | `PARFLOW_ENABLE_TOOLS=TRUE` | TCL and Python pre/post-processing libraries that run on the login node |

Both default to `TRUE` and build in one CMake invocation. On heterogeneous HPC
systems where login nodes differ from compute nodes you can build them in
separate build trees with different compilers. See the README "Building
simulator and tools support separately" section.

The minimum stack:

| Layer | Required | Recommended |
|-------|----------|-------------|
| C/C++/Fortran compiler | Yes | gcc 9+, ifort, or LLVM with Fortran |
| CMake | Yes | 3.22 or newer |
| TCL | Yes | tcl 8.6 (used by pftools and most test scripts) |
| MPI | Optional but standard | OpenMPI 4.x, MPICH 3.x, or vendor MPI |
| Python | Optional but recommended | Python 3.9+ for the modern pftools |
| Hypre | Optional, strongly recommended | 2.26.0 or 2.33.0 (needed for PFMG/SMG/MGSemi preconditioners) |
| Silo | Optional | 4.11 (for `.silo` output and VisIt) |
| HDF5 | Optional | with parallel support (required for NetCDF and PDI) |
| NetCDF-C and NetCDF-Fortran | Optional | 4.9.0 / 4.5.5 (`.nc` IO; needs HDF5) |
| PDI | Optional | 1.8.1 (parallel data interface, in-situ ready; needs HDF5) |
| SUNDIALS | Optional | for the modern KINSOL (default uses ParFlow's embedded copy) |
| CUDA | Optional | 11.x or 12.x for NVIDIA GPU acceleration |
| Kokkos | Optional | 4.2.01 for portable accelerator backend |
| RMM or Umpire | Optional | GPU pool allocator (pick one, never both) |

---

## Step 2: Get the source

```bash
git clone https://github.com/parflow/parflow.git
cd parflow
git tag --list 'v3.*' | tail -5    # see recent releases
```

`master` is the current released line, currently 3.14.1. Active development
happens through pull requests directly to `master`. There is no separate
`develop` branch.

Set the install location:

```bash
export PARFLOW_DIR=$HOME/parflow-install     # bash
# setenv PARFLOW_DIR $HOME/parflow-install   # csh/tcsh
```

`PARFLOW_DIR` is consulted by `pfrun` and the test scripts at runtime. Match
it to `CMAKE_INSTALL_PREFIX` later.

---

## Step 3: Install dependencies

### Ubuntu / Debian

```bash
sudo apt-get install -y \
    build-essential cmake gfortran tcl tcl-dev \
    libopenmpi-dev openmpi-bin \
    libhdf5-openmpi-dev libsilo-dev libhypre-dev \
    libnetcdf-dev libnetcdff-dev \
    python3 python3-pip
```

### macOS (Homebrew)

```bash
brew install cmake gcc tcl-tk open-mpi hdf5 silo hypre netcdf python
```

The README warns that Apple Clang has produced incorrect numerical results in
some configurations. On macOS, build a GCC toolchain via Spack or Homebrew
and force CMake to use it (`CC=gcc-12 CXX=g++-12 FC=gfortran-12 cmake ...`).

### NCAR Derecho / Casper, TACC, or other HPC

Use the local module system:

```bash
module load gcc openmpi cmake hdf5 silo hypre netcdf-mpi
```

Then check that `which mpicc` and `which mpif90` resolve to the loaded MPI.

### Spack one-liner

```bash
spack install parflow
```

Builds the entire dependency tree. Slow the first time but reproducible. See
`README-Spack.md` for full details.

---

## Step 4: Configure with CMake

Always build out of source.

```bash
mkdir build && cd build

cmake .. \
    -DCMAKE_INSTALL_PREFIX=${PARFLOW_DIR} \
    -DCMAKE_BUILD_TYPE=Release \
    -DPARFLOW_AMPS_LAYER=mpi1 \
    -DPARFLOW_HAVE_CLM=ON \
    -DPARFLOW_ENABLE_HYPRE=TRUE \
    -DPARFLOW_ENABLE_SILO=TRUE \
    -DPARFLOW_ENABLE_HDF5=TRUE \
    -DPARFLOW_ENABLE_NETCDF=TRUE \
    -DPARFLOW_ENABLE_TIMING=TRUE \
    -DPARFLOW_ENABLE_PYTHON=TRUE
```

Common CMake variables:

| Variable | What it does |
|----------|--------------|
| `CMAKE_INSTALL_PREFIX` | Where `make install` lays the binaries; set to `$PARFLOW_DIR` |
| `CMAKE_BUILD_TYPE` | `Release`, `Debug`, `RelWithDebInfo`. Pick one explicitly. |
| `PARFLOW_AMPS_LAYER` | Communication layer: `mpi1` (standard), `oas3` (for OASIS coupling), `seq` (serial) |
| `PARFLOW_HAVE_CLM` | Build the embedded Common Land Model |
| `PARFLOW_ENABLE_HYPRE` / `HYPRE_ROOT=...` | Enable Hypre preconditioners |
| `PARFLOW_ENABLE_SILO` / `SILO_ROOT=...` | Enable Silo output for VisIt |
| `PARFLOW_ENABLE_HDF5` / `HDF5_ROOT=...` | Required for NetCDF and PDI |
| `PARFLOW_ENABLE_NETCDF` | NetCDF output (requires HDF5) |
| `PDI_ROOT=/path/to/pdi/install` | Enable PDI parallel data interface |
| `SUNDIALS_ROOT=...` | Use the modern KINSOL from SUNDIALS instead of the embedded version |
| `PARFLOW_ACCELERATOR_BACKEND` | `none` (default), `cuda`, `kokkos`, `omp` |
| `KOKKOS_ROOT=...` | Required when accelerator backend is `kokkos` |
| `RMM_ROOT=...` or `UMPIRE_ROOT=...` | GPU pool allocator (pick one) |
| `CMAKE_CUDA_ARCHITECTURES` | e.g. `80` (A100), `90` (H100). Set explicitly to avoid building for too many SMs. |
| `PARFLOW_ENABLE_TIMING` | Per-routine wall-clock timers in the run output |
| `PARFLOW_ENABLE_PYTHON` | Build the Python pftools |
| `PARFLOW_ENABLE_KEYS_DOC` | Generate the keys documentation (RST) |
| `PARFLOW_ENABLE_NUOPC` | Build the NUOPC cap (couples ParFlow to ESMF apps) |
| `PARFLOW_ENABLE_DOXYGEN` | Build code documentation with `make doxygen` |
| `MPIEXEC` / `MPIEXEC_NUMPROC_FLAG` | Override the MPI launcher (mpiexec, mpirun, srun, aprun) |
| `TCL_TCLSH` | Force a specific tclsh (needed if TCL is in a non-standard location) |

If TCL is not in `/usr` or `/usr/local`:

```bash
-DTCL_TCLSH=${TCL_PREFIX}/bin/tclsh8.6
```

---

## Step 5: Build and install

```bash
make -j 8
make install
```

Build time: a few minutes on a laptop, ~10 minutes on an HPC login node with
all dependencies enabled. The install step copies the executable into
`${PARFLOW_DIR}/bin/parflow`, the libraries into `${PARFLOW_DIR}/lib/`, and
the TCL packages into `${PARFLOW_DIR}/lib/parflow/`.

Verify success:

```bash
ls ${PARFLOW_DIR}/bin/parflow
${PARFLOW_DIR}/bin/parflow -v       # prints version string
```

---

## Step 6: Run the regression test suite

```bash
cd build
make check
```

This runs `ctest` across the serial and parallel test problems. The output
ends with a pass/fail summary. The serial subset takes a few minutes; the
full parallel suite takes longer if you have a queueing-restricted login
node. PRs that break any test are rejected by GitHub Actions CI.

---

## Step 7: Smoke test a sample problem

```bash
cd ../test/tcl
tclsh default_single.tcl 1 1 1
```

The three numbers are the process topology `P Q R` along the X, Y, Z axes.
A `1 1 1` topology runs serial; `2 2 2` would launch eight MPI ranks.

For Python:

```bash
pip install pftools
cd ../python
python default_single.py 1 1 1
```

Output files land in the current working directory under
`<runname>.out.<varname>.<step>.pfb` (and `.silo`, `.nc` if those were
enabled in the input deck).

---

## Step 8: Build with an accelerator backend

### CUDA

```bash
cmake .. \
    -DCMAKE_INSTALL_PREFIX=${PARFLOW_DIR} \
    -DPARFLOW_AMPS_LAYER=mpi1 \
    -DCMAKE_BUILD_TYPE=Release \
    -DPARFLOW_ENABLE_TIMING=TRUE \
    -DPARFLOW_HAVE_CLM=ON \
    -DPARFLOW_ACCELERATOR_BACKEND=cuda \
    -DCMAKE_CUDA_ARCHITECTURES=80 \
    -DRMM_ROOT=${RMM_INSTALL}
```

You must have a CUDA toolkit (11.x or 12.x), a CUDA-aware MPI for best
performance, and an NVIDIA GPU with compute capability 6.0 or higher.

If `nvcc` cannot find MPI headers, set `CUDAHOSTCXX=mpicxx` before running
CMake.

### Kokkos (CUDA, HIP, SYCL, or host)

```bash
cmake .. \
    -DPARFLOW_AMPS_LAYER=mpi1 \
    -DPARFLOW_ACCELERATOR_BACKEND=kokkos \
    -DKOKKOS_ROOT=/path/to/kokkos \
    -DUMPIRE_ROOT=/path/to/umpire
```

ParFlow inspects the Kokkos installation and picks up whichever backend
Kokkos was built against (CUDA, HIP, SYCL, OpenMP target, or host serial).

### OpenMP (CPU only)

```bash
cmake .. -DPARFLOW_ACCELERATOR_BACKEND=omp
```

OpenMP and CUDA are mutually exclusive. At runtime control the thread count:

```bash
export OMP_NUM_THREADS=7
tclsh default_single.tcl 2 2 1     # 4 MPI ranks * 7 threads = 28 cores
```

See `gpu-and-performance.md` for the deeper story.

---

## Step 9: Build with PDI

PDI lets ParFlow stream output through HDF5 (and other plugins) controlled by
a YAML configuration file rather than hard-coded calls.

```bash
# Build PDI first
wget https://github.com/pdidev/pdi/archive/refs/tags/1.8.1.tar.gz
tar -xzf 1.8.1.tar.gz
cd pdi-1.8.1 && mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/pdi-install
make -j 8 install
export PDI_INSTALL=$HOME/pdi-install

# Then build ParFlow with PDI
cd /path/to/parflow/build
cmake .. \
    -DCMAKE_INSTALL_PREFIX=${PARFLOW_DIR} \
    -DPARFLOW_AMPS_LAYER=mpi1 \
    -DPARFLOW_ENABLE_HDF5=TRUE \
    -DPARFLOW_ENABLE_TIMING=TRUE \
    -DCMAKE_BUILD_TYPE=Release \
    -DPDI_ROOT=$PDI_INSTALL
```

At runtime copy `pfsimulator/third_party/pdi/conf.yml` into your working
directory and enable per-output `WritePDI*` keys. See
`reference/output-formats.md`.

---

## Step 10: Docker

ParFlow ships two Dockerfiles at the repo root: `Dockerfile` (CPU) and
`Dockerfile_CUDA` (NVIDIA GPU). A pre-built image is on Docker Hub.

```bash
# Pull and run a TCL example
docker pull parflow/parflow:version-3.14.1
docker run --rm -v $(pwd):/data parflow/parflow:version-3.14.1 \
    default_single.tcl 1 1 1

# Build locally
./bin/docker-build.sh
```

The `parflow/docker` separate repository contains the example wrapper
scripts. See `docker/README.md` in the source tree.

---

## Step 11: NUOPC cap

To couple ParFlow to an ESMF/NUOPC application:

```bash
cmake .. -DPARFLOW_ENABLE_NUOPC=ON
```

The cap source is in `pfnuopc/`. See its `README.md` and `esmxBuild.yaml`.

---

## Common install pitfalls

| Symptom | Cause | Fix |
|---------|-------|-----|
| `cmake` fails to find Hypre | `HYPRE_ROOT` unset or pointing to a partial install | Set `-DHYPRE_ROOT=...` to the install prefix that contains `lib/libHYPRE.so` and `include/HYPRE.h` |
| Linker complains about Hypre symbols | Hypre built with a different compiler than ParFlow | Rebuild Hypre with the same compiler suite, or use Spack |
| `cannot find -ltcl8.6` | TCL dev headers missing | `apt-get install tcl-dev` (or `brew install tcl-tk`); set `TCL_TCLSH` |
| `cannot find -lnetcdff` | NetCDF Fortran bindings missing | Install separately from the C library; `nf-config --flibs` |
| Numerical results disagree with reference on macOS | Apple Clang miscompilation | Build with GCC via Spack or Homebrew |
| `nvcc fatal: 'sm_60' not allowed` | CUDA 12+ dropped Pascal | Set `-DCMAKE_CUDA_ARCHITECTURES=80` (A100) or your actual SM |
| Forgot `make install`, `pfrun` cannot find tools | `PARFLOW_DIR` points to source, not install | Always `make install` after `make`; make sure `PARFLOW_DIR` matches `CMAKE_INSTALL_PREFIX` |
| `pfrun` exits with "cannot open file" on rank > 0 | Forgot to `pfdist` input PFBs | Call `pfdist` (TCL) or `run.dist()` (Python) before `pfrun` |
| `make check` fails on first parallel test | OpenMPI cannot oversubscribe | `export PARFLOW_MPIEXEC_EXTRA_FLAGS="--oversubscribe --mca mpi_yield_when_idle 1"` |
| `make check` fails only on macOS | Apple Clang again | See above |

For ongoing FAQs, see https://github.com/parflow/parflow/wiki/ParFlow-FAQ
and the [parflow-users mailing list](https://groups.google.com/g/parflow).

---

## Where to next

- Set up and run a real problem: `running-simulations.md`
- Understand the source layout before editing: `architecture.md`
- Build with GPU acceleration in earnest: `gpu-and-performance.md`
- Couple to CLM for land-surface processes: `coupling-with-clm.md`
- Diagnose a build failure in detail: `debugging.md`
