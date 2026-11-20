With MOZYME, `FORCE`, `FORCETS` and `THERMO` run every displaced SCF to a tight criterion, on the GPU when there is one.

<!-- figures -->
<sub>Figures: calculations with the CPU build of v1.2.1-gpu, laptop (Intel Core i7-8850H), one core unless a caption says otherwise, or published numbers where the caption says so. Scripts: [`scripts/wiki_figures`](https://github.com/juvenalyosa/mopac_gpu/tree/main/scripts/wiki_figures).</sub>
<!-- /figures -->

## 35. Vibrational frequencies and thermochemistry of a protein

`FORCE` computes the Hessian by finite differences of the gradient, `THERMO(298)` the enthalpy, entropy and heat capacity at 298 K. With MOZYME, FORCE converges every displaced SCF tightly (chignolin on an A100: about 2 minutes with four processes, see the next example).

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME FORCE THERMO(298) GEO_DAT="1UAO_opt.pdb"
Chignolin, frequencies
```

<!-- fig 35 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex35-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex35.png" alt="Vibrational spectrum of chignolin from FORCE THERMO(298) (transition dipoles), 71 minutes on one core" width="760">
</picture>

<sub>Vibrational spectrum of chignolin from `FORCE THERMO(298)` (transition dipoles), 71 minutes on one core. The one imaginary mode shows that this geometry is not an exact minimum.</sub>
<!-- /fig 35 -->

## 36. Frequencies over several GPU processes

`scripts/mozyme_parallel_force.py` splits the Hessian rows over several MOPAC processes (several per GPU, or one per GPU with `--gpus auto`) and assembles them; only standard MOPAC keywords are used.

```bash
python3 scripts/mozyme_parallel_force.py build/mopac 1UAO_opt.pdb \
    --keywords "PM7 MOZYME GEO-OK THERMO(298)" --workers 4 --work-dir chignolin_force
```

<!-- fig 36 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex36-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex36.png" alt="Frequencies from the parallel script (4 workers) against one MOPAC job, and the wall times" width="760">
</picture>

<sub>Frequencies from the parallel script (4 workers) against one MOPAC job, and the wall times. The largest differences are in the lowest modes.</sub>
<!-- /fig 36 -->

## 37. Frequencies of part of a protein: FORCETS

`FORCETS` (standard MOPAC) computes the Hessian of the atoms selected with `OPT(...)` only, here those within 4 Å of residue 46 of crambin (7.5 minutes on an A100).

Copy next to the input: [`tests/data/mozyme_gpu_reference/1CRN_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1CRN_opt.pdb)

```
PM7 MOZYME FORCETS THERMO(298) LET OPT("A46"=4) GEO_DAT="1CRN_opt.pdb"
Crambin, partial Hessian
```

<!-- fig 37 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex37-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex37.png" alt="The atoms selected by OPT(A46=4), whose Hessian FORCETS computes (FORCETS itself was not run for this figure)." width="760">
</picture>

<sub>The atoms selected by `OPT("A46"=4)`, whose Hessian `FORCETS` computes (FORCETS itself was not run for this figure).</sub>
<!-- /fig 37 -->
