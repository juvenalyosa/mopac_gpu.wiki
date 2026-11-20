COSMO implicit solvent with MOZYME runs on the GPU. For anything that moves the atoms (optimization, frequencies, dynamics) add `SWIG`. Explicit water: see [QM/MM with OpenMM](Examples-QM-MM-with-OpenMM).

## 15. Single point in water (COSMO)

`EPS=78.4` is the dielectric constant of water. COSMO runs on the GPU with MOZYME (crambin: 1.7 s against 30 s on one CPU core).

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME 1SCF EPS=78.4 GEO_DAT="1UAO_opt.pdb"
Chignolin in water
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20).</sub>

## 16. Smooth COSMO surface: SWIG

**New keyword.** The standard COSMO surface changes in steps as atoms move, which gives a discontinuous energy. `SWIG` (switching/Gaussian surface of Lange and Herbert) makes it smooth, with a consistent gradient. Use it for optimizations, frequencies and dynamics in water.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME 1SCF GRADIENTS EPS=78.4 SWIG GEO_DAT="1UAO_opt.pdb"
Chignolin in water, smooth surface
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20).</sub>

## 17. Optimization in water

`TRUST` and `SWIG` together: a smooth surface and an optimizer that never undoes a step.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME EPS=78.4 SWIG TRUST CYCLES=100 GEO_DAT="1UAO_opt.pdb" PDBOUT
Chignolin optimized in water
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20), shortened to `CYCLES=3`.</sub>

## 18. Optimization in water with PM6-D3H4

Dispersion and hydrogen-bond corrections plus implicit solvent.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM6-D3H4 MOZYME EPS=78.4 SWIG TRUST CYCLES=300 GEO_DAT="1UAO_opt.pdb" PDBOUT
Chignolin, PM6-D3H4 in water
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20), shortened to `CYCLES=3`.</sub>

## 19. DNA in water

COSMO with a nucleic acid (DNA dodecamer: 1.8 s on the GPU, 32 s on one CPU core).

Copy next to the input: [`benchmarks/publication_inputs/hydrogenated/dna_dodecamer_1bna_hydrogenated.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/benchmarks/publication_inputs/hydrogenated/dna_dodecamer_1bna_hydrogenated.pdb)

```
PM7 MOZYME 1SCF EPS=78.4 GEO_DAT="dna_dodecamer_1bna_hydrogenated.pdb"
DNA dodecamer in water
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20).</sub>
