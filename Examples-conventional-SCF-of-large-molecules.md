Without `MOZYME`, molecules of 300 orbitals or more build their Fock matrix on the GPU, and from 400 basis functions they diagonalize with cuSOLVER. Smaller molecules run on the CPU.

## 49. A large molecule without MOZYME

Molecules of 300 orbitals or more build their Fock matrix on the GPU; the diagonalization uses cuSOLVER from 400 basis functions. Geometry: the hydrogen-terminated graphene flake C₁₉₂H₃₈ of the repository. `PULAY` (standard MOPAC) is needed here. Without it, on the CPU of a laptop, the SCF converged only after MOPAC had forced all its convergers on, after 49 minutes, and in a state 8.4 kcal/mol higher (2501.34 against 2492.93 kcal/mol); with it, the same job with the gradient took 49 s.

Geometry from [`benchmarks/publication_inputs/mop/material_graphene_nanoflake_c192h38.mop`](https://github.com/juvenalyosa/mopac_gpu/blob/main/benchmarks/publication_inputs/mop/material_graphene_nanoflake_c192h38.mop) (its atom and `Tv` lines follow the two header lines)

```
PM7 XYZ 1SCF GRADIENTS PULAY GEO-OK
Graphene flake C192H38

C    -18.446341    -7.810000     0.000000
C    -17.216585    -7.100000     0.000000
C    -17.216585    -5.680000     0.000000
... (230 atoms in all)
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20).</sub>

## 50. An open-shell molecule: UHF

Chignolin cation as a UHF doublet (conventional SCF).

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 UHF 1SCF GRADIENTS CHARGE=1 DOUBLET GEO_DAT="1UAO_opt.pdb"
Chignolin cation, UHF
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20).</sub>

## 51. Half-electron C.I. with analytic gradient

An RHF doublet uses the half-electron method; its gradient comes from one Z-vector solve instead of finite differences of the C.I. energy.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 RHF 1SCF GRADIENTS CHARGE=1 DOUBLET GEO-OK GEO_DAT="1UAO_opt.pdb"
Chignolin cation, half-electron
```

`GEO-OK` is required: MOPAC refuses an RHF radical without it.

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20).</sub>

## 52. Bond orders and valences: BONDS

`BONDS` (standard MOPAC) prints the bond-order matrix and the valences; useful to check the electronic structure of a large conjugated molecule.

Geometry from [`benchmarks/publication_inputs/mop/material_graphene_nanoflake_c192h38.mop`](https://github.com/juvenalyosa/mopac_gpu/blob/main/benchmarks/publication_inputs/mop/material_graphene_nanoflake_c192h38.mop) (its atom and `Tv` lines follow the two header lines)

```
PM7 XYZ 1SCF PULAY BONDS GEO-OK
Graphene flake, bond orders

C    -18.446341    -7.810000     0.000000
C    -17.216585    -7.100000     0.000000
C    -17.216585    -5.680000     0.000000
... (230 atoms in all)
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20).</sub>
