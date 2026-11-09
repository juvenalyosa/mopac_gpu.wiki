With MOZYME, `FORCE`, `FORCETS` and `THERMO` run every displaced SCF to a tight criterion, on the GPU when there is one.

## 35. Vibrational frequencies and thermochemistry of a protein

`FORCE` computes the Hessian by finite differences of the gradient, `THERMO(298)` the enthalpy, entropy and heat capacity at 298 K. With MOZYME, FORCE converges every displaced SCF tightly (chignolin on an A100: about 2 minutes with four processes, see the next example).

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME FORCE THERMO(298) GEO_DAT="1UAO_opt.pdb"
Chignolin, frequencies
```

## 36. Frequencies over several GPU processes

`scripts/mozyme_parallel_force.py` splits the Hessian rows over several MOPAC processes (several per GPU, or one per GPU with `--gpus auto`) and assembles them; only standard MOPAC keywords are used.

```bash
python3 scripts/mozyme_parallel_force.py build/mopac 1UAO_opt.pdb \
    --keywords "PM7 MOZYME GEO-OK THERMO(298)" --workers 4 --work-dir chignolin_force
```

## 37. Frequencies of part of a protein: FORCETS

`FORCETS` (standard MOPAC) computes the Hessian of the atoms selected with `OPT(...)` only, here those within 4 Å of residue 46 of crambin (7.5 minutes on an A100).

Copy next to the input: [`tests/data/mozyme_gpu_reference/1CRN_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1CRN_opt.pdb)

```
PM7 MOZYME FORCETS THERMO(298) LET OPT("A46"=4) GEO_DAT="1CRN_opt.pdb"
Crambin, partial Hessian
```
