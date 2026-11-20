COSMO implicit solvent with MOZYME runs on the GPU. For anything that moves the atoms (optimization, frequencies, dynamics) add `SWIG`. Explicit water: see [QM/MM with OpenMM](Examples-QM-MM-with-OpenMM).

<!-- figures -->
<sub>Figures: calculations with the CPU build of v1.2.1-gpu, laptop (Intel Core i7-8850H), one core unless a caption says otherwise, or published numbers where the caption says so. Scripts: [`scripts/wiki_figures`](https://github.com/juvenalyosa/mopac_gpu/tree/main/scripts/wiki_figures).</sub>
<!-- /figures -->

## 15. Single point in water (COSMO)

`EPS=78.4` is the dielectric constant of water. COSMO runs on the GPU with MOZYME (crambin: 1.7 s against 30 s on one CPU core).

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME 1SCF EPS=78.4 GEO_DAT="1UAO_opt.pdb"
Chignolin in water
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20).</sub>

<!-- fig 15 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex15-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex15.png" alt="Chignolin in its COSMO cavity (the surface is PyMOL's) and the heats in vacuum and in water." width="760">
</picture>

<sub>Chignolin in its COSMO cavity (the surface is PyMOL's) and the heats in vacuum and in water.</sub>
<!-- /fig 15 -->

## 16. Smooth COSMO surface: SWIG

**New keyword.** The standard COSMO surface changes in steps as atoms move, which gives a discontinuous energy. `SWIG` (switching/Gaussian surface of Lange and Herbert) makes it smooth, with a consistent gradient. Use it for optimizations, frequencies and dynamics in water.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME 1SCF GRADIENTS EPS=78.4 SWIG GEO_DAT="1UAO_opt.pdb"
Chignolin in water, smooth surface
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20).</sub>

<!-- fig 16 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex16-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex16.png" alt="Heat while atom 50 moves in 0.001-Å steps, and the tangent given by the analytic gradient at 0" width="760">
</picture>

<sub>Heat while atom 50 moves in 0.001-Å steps, and the tangent given by the analytic gradient at 0. With the standard surface the analytic gradient (+0.358 kcal/(mol Å)) differs from the slope of the heats (+0.232); with `SWIG` they agree (−0.322 and −0.325). For this atom the heats are smooth with both surfaces at this resolution.</sub>
<!-- /fig 16 -->

## 17. Optimization in water

`TRUST` and `SWIG` together: a smooth surface and an optimizer that never undoes a step.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME EPS=78.4 SWIG TRUST CYCLES=100 GEO_DAT="1UAO_opt.pdb" PDBOUT
Chignolin optimized in water
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20), shortened to `CYCLES=3`.</sub>

<!-- fig 17 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex17-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex17.png" alt="Heat and gradient norm over 40 cycles (the input asks for 100)." width="760">
</picture>

<sub>Heat and gradient norm over 40 cycles (the input asks for 100).</sub>
<!-- /fig 17 -->

## 18. Optimization in water with PM6-D3H4

Dispersion and hydrogen-bond corrections plus implicit solvent.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM6-D3H4 MOZYME EPS=78.4 SWIG TRUST CYCLES=300 GEO_DAT="1UAO_opt.pdb" PDBOUT
Chignolin, PM6-D3H4 in water
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20), shortened to `CYCLES=3`.</sub>

<!-- fig 18 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex18-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex18.png" alt="Heat and gradient norm over 40 cycles (the input asks for 300)." width="760">
</picture>

<sub>Heat and gradient norm over 40 cycles (the input asks for 300).</sub>
<!-- /fig 18 -->

## 19. DNA in water

COSMO with a nucleic acid (DNA dodecamer: 1.8 s on the GPU, 32 s on one CPU core).

Copy next to the input: [`benchmarks/publication_inputs/hydrogenated/dna_dodecamer_1bna_hydrogenated.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/benchmarks/publication_inputs/hydrogenated/dna_dodecamer_1bna_hydrogenated.pdb)

```
PM7 MOZYME 1SCF EPS=78.4 GEO_DAT="dna_dodecamer_1bna_hydrogenated.pdb"
DNA dodecamer in water
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20).</sub>

<!-- fig 19 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex19-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex19.png" alt="The DNA dodecamer (solvent-accessible surface drawn by PyMOL) and the change of the heat from vacuum to water." width="760">
</picture>

<sub>The DNA dodecamer (solvent-accessible surface drawn by PyMOL) and the change of the heat from vacuum to water.</sub>
<!-- /fig 19 -->
