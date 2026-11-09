On the GPU each optimization cycle starts from the orbitals of the previous one, already in device memory: a cycle of crambin (642 atoms) takes about 0.27 s on an A100, one of adenylate kinase (6 689 atoms) about 1.7 s.

## 20. Optimization with the trust-region optimizer: TRUST

**New keyword.** The line searches of the default L-BFGS-B fail on the small noise of the MOZYME SCF. `TRUST` is a trust-region L-BFGS: the step radius follows how well the model predicted the energy, and no step is ever undone, so the localized orbitals of the last SCF stay valid for the next one.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME TRUST CYCLES=200 GEO_DAT="1UAO_opt.pdb" PDBOUT
Chignolin, optimization
```

<sub>Checked: runs with the CPU build of the main branch (November 2026), shortened to `CYCLES=3`.</sub>

## 21. Stop at a gradient norm

`GNORM=n` (standard MOPAC) ends the optimization when the gradient norm falls below n kcal/mol/Å.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME TRUST GNORM=5 CYCLES=500 GEO_DAT="1UAO_opt.pdb" PDBOUT
Chignolin, optimization to GNORM 5
```

<sub>Checked: runs with the CPU build of the main branch (November 2026), shortened to `CYCLES=3`.</sub>

## 22. Smooth hydrogen bonds: HB-SMOOTH

**New keyword.** The PM6-DH+ / PM7 hydrogen-bond correction has kinks in its angular terms; an optimizer or a dynamics run can get stuck on them. `HB-SMOOTH` replaces them by smooth functions (the QM/MM driver always uses it).

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME TRUST HB-SMOOTH CYCLES=200 GEO_DAT="1UAO_opt.pdb" PDBOUT
Chignolin, optimization with smooth H-bond terms
```

<sub>Checked: runs with the CPU build of the main branch (November 2026), shortened to `CYCLES=3`.</sub>

## 23. Continue an optimization that hit the cycle limit

MOPAC leaves a restart file `<input>.res`. Run the same input with `RESTART` (the GPU starts a fresh SCF, the geometry and Hessian come from the file).

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME CYCLES=200 RESTART GEO_DAT="1UAO_opt.pdb" PDBOUT
Chignolin, optimization continued
```

## 24. Write the final geometry as a PDB file

A `1SCF RESTART` job reads the last geometry from the restart file and writes it with `PDBOUT`.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME 1SCF RESTART PDBOUT GEO_DAT="1UAO_opt.pdb"
Final geometry of the optimization
```

## 25. Optimize part of a protein

`OPT("label"=d)` (standard MOPAC) optimizes only the atoms within d Å of the atoms whose PDB label contains the text; the rest stays fixed. Here: within 4 Å of residue 46 of crambin.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1CRN_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1CRN_opt.pdb)

```
PM7 MOZYME TRUST CYCLES=100 OPT("A46"=4) GEO_DAT="1CRN_opt.pdb" PDBOUT
Crambin, around residue 46
```

<sub>Checked: runs with the CPU build of the main branch (November 2026), shortened to `CYCLES=1`.</sub>
