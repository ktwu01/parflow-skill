# GPU and Performance Tuning

ParFlow has three accelerator backends (`cuda`, `kokkos`, `omp`) plus the
default CPU MPI build. This page covers when to use which, how to configure
the build, how to map MPI to GPUs, and the preconditioner trade-offs that
matter on accelerator hardware.

The GPU path is still labeled "in beta" in the README. Production scaling
runs work but expect occasional rough edges.

---

## Backend selection

```bash
cmake .. -DPARFLOW_ACCELERATOR_BACKEND=<value>
```

| Value | Hardware | Notes |
|-------|----------|-------|
| `none` | CPU MPI only | The default; safest for new builds |
| `cuda` | NVIDIA GPU (compute capability 6.0+) | Direct CUDA path |
| `kokkos` | NVIDIA, AMD, Intel GPU, OpenMP host | Portable; backend determined by Kokkos build |
| `omp` | CPU multicore | Compatible with MPI; not compatible with `cuda` |

`cuda` and `omp` are mutually exclusive. `kokkos` with a CUDA-enabled Kokkos
install gives you GPU; with an OpenMP-host Kokkos install gives you CPU
multicore.

---

## CUDA backend

```bash
cmake .. \
    -DCMAKE_INSTALL_PREFIX=${PARFLOW_DIR} \
    -DPARFLOW_AMPS_LAYER=mpi1 \
    -DCMAKE_BUILD_TYPE=Release \
    -DPARFLOW_ENABLE_TIMING=TRUE \
    -DPARFLOW_HAVE_CLM=ON \
    -DPARFLOW_ACCELERATOR_BACKEND=cuda \
    -DCMAKE_CUDA_ARCHITECTURES=80     # A100 = 80, H100 = 90, V100 = 70
```

Pin `CMAKE_CUDA_ARCHITECTURES` explicitly. The default tries to build for
`sm_60`, `sm_70`, and `sm_80`, which fails on CUDA 12+ (Pascal dropped) and
wastes compile time on architectures you do not have.

If `nvcc` cannot find MPI headers:

```bash
export CUDAHOSTCXX=mpicxx
```

For best performance use a CUDA-aware MPI (OpenMPI built with `--with-cuda`,
MVAPICH2-GDR, or the cluster vendor's CUDA MPI).

### CUDA Compute Capability minimum

ParFlow requires CC 6.0 (Pascal) or later. Volta (V100, CC 7.0), Ampere
(A100, CC 8.0), and Hopper (H100, CC 9.0) are all supported. CUDA toolkit
11 supports CC 6.0/7.0/8.0; CUDA toolkit 12 dropped 6.0 (Pascal).

---

## Kokkos backend

Kokkos lets one build target NVIDIA, AMD, Intel GPUs, or pure CPU host
without changing ParFlow source. Build Kokkos first against your target
backend:

```bash
# Example: Kokkos with CUDA on A100
cd kokkos-source && mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/kokkos-cuda \
    -DKokkos_ENABLE_CUDA=ON \
    -DKokkos_ARCH_AMPERE80=ON
make -j 8 install
```

Then build ParFlow:

```bash
cmake .. \
    -DPARFLOW_AMPS_LAYER=mpi1 \
    -DPARFLOW_ACCELERATOR_BACKEND=kokkos \
    -DKOKKOS_ROOT=$HOME/kokkos-cuda \
    -DUMPIRE_ROOT=$HOME/umpire-install
```

ParFlow inspects the Kokkos install:

| Kokkos backend | Detected ParFlow flag |
|----------------|----------------------|
| `Kokkos_ENABLE_CUDA` | `KOKKOS_ENABLE_CUDA=yes` |
| `Kokkos_ENABLE_HIP` | `KOKKOS_ENABLE_HIP=yes` (AMD GPUs) |
| `Kokkos_ENABLE_SYCL` | `KOKKOS_ENABLE_SYCL=yes` (Intel GPUs) |
| `Kokkos_ENABLE_OPENMP_TARGET` | `KOKKOS_ENABLE_OPENMP_TARGET=yes` |
| (host only) | `KOKKOS_ENABLE_SERIAL=yes` |

Kokkos version 4.2.01 is the supported reference (3.13.0+).

---

## Memory pool: RMM or Umpire

GPU malloc/free is expensive. Pool allocators reuse buffers across solver
iterations. Pick exactly one:

| Allocator | Source | When to use |
|-----------|--------|-------------|
| **RMM** | RAPIDS Memory Manager | NVIDIA-only, lighter weight, current version 25.10.00a |
| **Umpire** | LLNL | Multi-vendor, more knobs, integrates with Camp |

Configure:

```bash
# RMM
cmake .. -DPARFLOW_ACCELERATOR_BACKEND=cuda -DRMM_ROOT=/path/to/rmm
# Umpire
cmake .. -DPARFLOW_ACCELERATOR_BACKEND=cuda -DUMPIRE_ROOT=/path/to/umpire
```

Setting both at once is a CMake fatal error (3.14.1).

---

## OpenMP backend (CPU only)

```bash
cmake .. -DPARFLOW_ACCELERATOR_BACKEND=omp
```

Requires OpenMP 4.5 (GCC 7.2+ confirmed). Compatible with MPI; not
compatible with the `cuda` backend.

Configure thread count at runtime:

```bash
export OMP_NUM_THREADS=7
tclsh default_single.tcl 2 2 1     # 4 ranks * 7 threads = 28 cores
```

For OpenMPI thread pinning:

```bash
mpirun --map-by socket:PE=$OMP_NUM_THREADS -n 4 parflow my_run
```

Without explicit `--map-by`, OpenMPI may pin all OpenMP threads to a single
core, killing performance.

OpenMP is "in beta": expect saturation/pressure tolerances around 1e-17
between OpenMP and serial runs. Loop definitions live in `pf_omploops.h`.

---

## Mapping MPI ranks to GPUs

ParFlow auto-maps via:

```c
cudaSetDevice(node_local_rank % local_num_devices);
```

Best practice:

| Hardware per node | MPI ranks per node |
|-------------------|--------------------|
| 1 GPU | 1 rank |
| 4 GPUs | 4 ranks |
| 8 GPUs | 8 ranks |

Launching more ranks than GPUs on a node requires CUDA Multi-Process
Service (MPS) and typically loses performance.

Slurm example, 2 nodes, 4 A100s each:

```bash
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=4
#SBATCH --gpus-per-task=1

# Process topology: P*Q*R = 8 ranks
tclsh my_run.tcl 4 2 1
```

---

## GPUDirect (P2P/RDMA)

By default ParFlow GPU builds copy ghost-cell data through a CPU staging
buffer before MPI. Skip the copy with:

```bash
export PARFLOW_USE_GPUDIRECT=1
```

This requires a CUDA-aware MPI. For the CUDA backend, ParFlow passes pinned
GPU pointers; for the Kokkos backend, the MPI library must support Unified
Memory.

---

## Preconditioner trade-offs on GPU

This is the most consequential GPU choice in the input deck.

| Preconditioner | CPU | GPU | Overland flow on GPU |
|----------------|-----|-----|----------------------|
| `PFMG` | Default; fast on structured | Works for spinup but slow | Not supported on GPU |
| `SMG` | Slower than PFMG, more robust | Works | Not supported on GPU |
| `MGSemi` | Comparable to PFMG | **The only Jacobian-true preconditioner with full GPU support** | **Yes (3.14.1+)** |

For GPU runs with overland flow:

```tcl
pfset Solver.Linear.Preconditioner       MGSemi
pfset Solver.Nonlinear.UseJacobian       True
```

Without these, a GPU build that includes `OverlandFlow`,
`OverlandKinematic`, or `OverlandDiffusive` boundary conditions will fall
back to CPU paths.

---

## Reproducibility caveat

> Two subsequent runs of the same input script using the same compiled
> executable are not guaranteed to produce identical results.

This is expected. GPU atomics reorder floating-point reductions across
runs. When testing or comparing, use a relative tolerance (the regression
suite uses `pf_test_file_with_abs` with absolute tolerance, e.g., 1e-12).

---

## Profiling and timing

```bash
cmake .. -DPARFLOW_ENABLE_TIMING=TRUE
```

Adds per-routine wall-clock timers. The runtime log prints a timing summary
at the end with the total time spent in each major routine (NLSolve,
LinearSolve, ApplyMatrix, etc.).

NetCDF I/O timing is also reported (3.14.1+).

For CUDA profiling:

```bash
nsys profile -o my_run.nsys-rep --trace=cuda,nvtx,mpi mpirun -n 4 parflow my_run
nsight-sys my_run.nsys-rep
```

---

## Scaling guidance

ParFlow is well-suited to weak scaling on structured grids. Heuristics:

- **Small problems (under 1M cells)**: GPU initialization overhead dominates;
  CPU MPI builds are usually faster.
- **Medium (1M to 100M cells)**: Single-node GPU starts to pay off, especially
  with MGSemi preconditioner.
- **Large (100M+ cells)**: Multi-node GPU with GPUDirect and a CUDA-aware MPI
  is the canonical configuration.

The CONUS1 (continental US, 1 km, ~316 million cells) and CONUS2 setups are
the canonical large-scale ParFlow benchmarks.

The `performance_tests/inactive_active_time/` directory contains
ParFlow's own benchmarking case.

---

## Common GPU and OpenMP pitfalls

| Symptom | Cause | Fix |
|---------|-------|-----|
| `nvcc fatal: 'sm_60' not allowed` | CUDA 12+ dropped Pascal | Set `-DCMAKE_CUDA_ARCHITECTURES=80` (or your real SM) |
| `nvcc cannot find mpi.h` | nvcc using non-MPI C++ host compiler | `export CUDAHOSTCXX=mpicxx` before CMake |
| GPU build runs slowly on test problems | Initialization overhead vs. tiny grid | Test with at least 1M cells; small grids favor CPU |
| Only one GPU active per node | Forgot to launch one MPI rank per GPU | Slurm: `--ntasks-per-node = num_gpus_per_node` |
| OverlandFlow disabled on GPU | Wrong preconditioner | `Solver.Linear.Preconditioner MGSemi` and `Solver.Nonlinear.UseJacobian True` |
| Two runs differ at 1e-15 | GPU atomics reorder reductions | Expected; use tolerance-based comparisons |
| `PARFLOW_USE_GPUDIRECT` causes MPI errors | MPI not CUDA-aware (or Kokkos build needs UM) | Build OpenMPI with `--with-cuda`; or unset GPUDIRECT |
| OpenMP threads pinned to one core | OpenMPI default mapping | `mpirun --map-by socket:PE=$OMP_NUM_THREADS ...` |
| `cudaErrorInvalidDevice` | More ranks than GPUs without MPS | Launch one rank per GPU, or enable CUDA MPS |
| `RMM` and `UMPIRE` both passed to CMake | Pick one | Remove one of `-DRMM_ROOT` / `-DUMPIRE_ROOT` |

---

## Where to next

- Build details for any backend: `getting-started.md`
- Choosing the right preconditioner physics-side: `physics-and-numerics.md`
- Run mode and topology configuration: `running-simulations.md`
- Diagnose a hang or wrong-result GPU run: `debugging.md`
