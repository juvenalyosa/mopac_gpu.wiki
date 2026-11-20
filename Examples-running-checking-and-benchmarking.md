Tests, diagnostics and the benchmark suite.

<!-- figures -->
<sub>Figures: calculations with the CPU build of v1.2.1-gpu, laptop (Intel Core i7-8850H), one core unless a caption says otherwise, or published numbers where the caption says so. Scripts: [`scripts/wiki_figures`](https://github.com/juvenalyosa/mopac_gpu/tree/main/scripts/wiki_figures).</sub>
<!-- /figures -->

## 59. Check the installation

Runs crambin on the CPU and on the GPU and compares heats, gradients, the CPU fallback and `NOGPU`; it must end with `all checks passed`.

```bash
cd tests
python3 check_mozyme_gpu_tolerance.py ../build/mopac \
    ../benchmarks/publication_inputs/mop/protein_crambin_1crn.mop \
    ../benchmarks/publication_inputs/mop/protein_crambin_1crn_opt.mop \
    --handback ../benchmarks/publication_inputs/mop/protein_crambin_1crn_denout.mop
```

<!-- fig 59 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex59-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex59.png" alt="Largest difference between GPU and CPU heats in the benchmark checks" width="760">
</picture>

<sub>Largest difference between GPU and CPU heats in the benchmark checks; numbers published in the [README](https://github.com/juvenalyosa/mopac_gpu#readme) (A100 benchmark, commit `c85eb96d`).</sub>
<!-- /fig 59 -->

## 60. Check the solids path

Compares the device one-electron matrix, Fock matrix and gradient with the CPU loops for the repository cells.

```bash
python3 tests/check_materials_gpu.py build/mopac --medium quartz,silicon,rutile
```

<!-- fig 60 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex60-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex60.png" alt="The cells of tests/data/materials/small." width="760">
</picture>

<sub>The cells of `tests/data/materials/small`.</sub>
<!-- /fig 60 -->

## 61. Check the QM/MM long-range electrostatics

Twenty checks of the QM–MM PME against a direct Ewald sum (Madelung constant, potentials, forces); no MOPAC needed, `--gpu` also tests the CuPy grid.

```bash
python3 tests/check_qmmm_pme_ewald.py --gpu
```

<sub>Checked: without `--gpu`, all 11 checks passed on the main branch after commit `ef0e500d`, which fixed the test itself; in release v1.2-gpu the test stops with an `AttributeError` before its third check.</sub>

<!-- fig 61 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex61-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex61.png" alt="The 11 CPU checks of tests/check_qmmm_pme_ewald.py: value and tolerance of each (unit in brackets)." width="760">
</picture>

<sub>The 11 CPU checks of `tests/check_qmmm_pme_ewald.py`: value and tolerance of each (unit in brackets).</sub>
<!-- /fig 61 -->

## 62. Where did the time go: TIMES and MOPAC_GPU_PROFILE

`TIMES` (standard MOPAC) prints the time of each stage; `MOPAC_GPU_PROFILE=1` adds the device timings.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME 1SCF TIMES GEO_DAT="1UAO_opt.pdb"
Chignolin, stage times
```

```bash
MOPAC_GPU_PROFILE=1 mopac job.mop
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20).</sub>

<!-- fig 62 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex62-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex62.png" alt="Time of the stages of the SCF reported by TIMES for this job." width="760">
</picture>

<sub>Time of the stages of the SCF reported by `TIMES` for this job.</sub>
<!-- /fig 62 -->

## 63. Show which GPU is used

`MOPAC_GPU_DEBUG=1` prints the detected GPUs, the device chosen and the MOZYME GPU settings in the output.

```bash
MOPAC_GPU_DEBUG=1 mopac job.mop
nvidia-smi   # memory in use while it runs
```

<!-- fig 63 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex63-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex63.png" alt="FP64 rate and memory bandwidth of NVIDIA GPUs, vendor data as listed in the README (Which GPU?)" width="760">
</picture>

<sub>FP64 rate and memory bandwidth of NVIDIA GPUs, vendor data as listed in the README (*Which GPU?*); only the A100 and the T4 were timed with this code.</sub>
<!-- /fig 63 -->

## 64. Run the benchmark suite

Every benchmark of the README tables. `--quick` runs one small case per experiment (a test of the pipeline); `--exp` picks experiments.

```bash
python3 scripts/paper/paper_bench.py --mopac build/mopac --libmopac build/libmopac.so --out results --quick
python3 scripts/paper/paper_bench.py --mopac build/mopac --out results --exp mozyme_sp,solids
python3 scripts/paper/paper_figures.py results
```

<!-- fig 64 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex64-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex64.png" alt="Speed-up of the A100 against the system size" width="760">
</picture>

<sub>Speed-up of the A100 against the system size; numbers published in the [README](https://github.com/juvenalyosa/mopac_gpu#readme) (A100 benchmark, commit `c85eb96d`).</sub>
<!-- /fig 64 -->
