## What runs on the GPU

| Calculation | On the GPU | On the CPU |
|---|---|---|
| MOZYME | SCF loop, initial orbitals, one-electron matrix, gradient, dispersion and H-bond corrections, COSMO | set-up, one-centre terms |
| Conventional SCF, solids with `Tv` above 100 atoms | one-electron matrix, two-centre Fock terms, diagonalization, pseudo-diagonalization, gradient | one-centre terms, far periodic images |
| Conventional SCF, molecules ≥ 300 orbitals | Fock matrix; diagonalization from 400 basis functions; gradient | the rest |
| Smaller molecules and solids | — | everything |
| QM/MM | OpenMM, PME grid (CuPy), MOPAC for QM regions above 100 atoms | MOPAC for QM regions up to 100 atoms |

The electronic state (orbitals, density, Fock matrix) stays in device memory between geometry steps of an
optimization, a dynamics run or a frequency calculation.

## Switches

| Keyword or environment variable | Effect |
|---|---|
| *(nothing)* | Use the GPU when one with compute capability ≥ 7.0 is present |
| `NOGPU` (keyword) | This job on the CPU code path |
| `MOPAC_NOGPU=1` | Every job from this shell on the CPU |
| `MOPAC_FORCEGPU=1` | Use the GPU even for small solids or with `NOGPU` |
| `MOPAC_PDIAG=0` | No pseudo-diagonalization in the conventional SCF (full diagonalization every iteration) |
| `MOPAC_GPU_DEBUG=1` | Print the detected GPUs and the settings in the output |
| `MOPAC_GPU_PROFILE=1` | Device timings of the stages |
| `MOPAC_GPU_GRAD_CHECK=1`, `MOPAC_GPU_HCORE_CHECK=1`, `MOPAC_GPU_DISP_CHECK=1` | Evaluate the GPU and the CPU version of a stage and print the difference (slow; for testing) |
| `MOPAC_DETERMINISTIC=1` | cuBLAS without atomics |
| `CUDA_VISIBLE_DEVICES=1` | Pick the GPU (standard CUDA) |

## What the output says

```
 [MOZYME GPU] resident SCF enabled by default (disable with NOGPU or MOPAC_NOGPU=1)
 [MOZYME GPU SCF] status=success reason=backend_complete code=0 iterations=42
```

`status=success`: the SCF ran on the GPU. `status=fallback_cpu`: something did not fit or did not converge on the
device, and the CPU code finished the SCF from the current state; the result is correct, at CPU speed. The reason
follows on the same line.

## Reproducibility

The orbital rotations of the MOZYME SCF run in parallel and their order depends on timing, so two GPU runs of the
same input differ at the level of the SCF criterion (typically 0.01 kcal/mol at the default criterion, 5·10⁻⁵ with
`SCFCRT=1.D-6`). For energy differences that matter at 0.1 kcal/mol, use a tight criterion.

## Memory

Device memory grows with the system: in the benchmarks 2–4 GiB up to 2 000 atoms, 8.9 GiB for a 6 689-atom protein,
28.6 GiB for a 21 156-atom water cluster (A100, 40 GB). Several MOPAC processes can share one GPU (see the parallel
`FORCE` example).
