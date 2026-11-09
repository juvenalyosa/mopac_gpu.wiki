MOPAC computes the QM region in the field of the MM charges; OpenMM does everything else (force field, water, constraints, integrator, thermostat, reporters). Requirements: OpenMM ≥ 8.4, NumPy, SciPy, optionally CuPy, and `build/libmopac.so` from the GPU build. Units in `run_qmmm_md.py`: `--padding` in nm, `--ron`/`--roff` in Å, `--dt` in fs. Details: [`docs/QMMM_OPENMM.md`](https://github.com/juvenalyosa/mopac_gpu/blob/main/docs/QMMM_OPENMM.md).

## 53. A side chain as the QM region

`run_qmmm_md.py` adds hydrogens and a water box, equilibrates the MM system, cuts the QM region (here the side chain of residue 2, with a link atom on CA–CB) and runs NVT. QM regions of up to 100 atoms run MOPAC on the CPU; OpenMM still uses the GPU.

```bash
python3 scripts/qmmm/run_qmmm_md.py 1UAO_opt.pdb --libmopac build/libmopac.so \
    --qm-residues 2 --qm-sidechain --steps 1000 --dt 0.5 --platform CUDA
```

<sub>Checked: 10 steps plus 10 NVE steps with OpenMM 8.6.1 on its CPU platform (`--platform CPU --mm-equil-ps 0.2`) and the CPU library.</sub>

## 54. A whole peptide as the QM region, with an NVE check

Residues 1–10 of chignolin (138 QM atoms, on the GPU: 0.19 s per step on an A100). `--nve 400` adds 400 NVE steps at the end and reports the energy change.

```bash
python3 scripts/qmmm/run_qmmm_md.py 1UAO_opt.pdb --libmopac build/libmopac.so \
    --qm-residues 1,2,3,4,5,6,7,8,9,10 --padding 2.5 --ron 6 --roff 8 \
    --steps 400 --nve 400 --platform CUDA
```

## 55. An enzyme active site with protonation states and distances

Trypsin–BPTI (PDB 2PTC): the side chains of the catalytic triad (`E:57:sc` = chain E, residue 57, side chain) and two residues of the inhibitor as QM region, His57 as HID, and three distances followed during the run.

```bash
wget https://files.rcsb.org/download/2PTC.pdb
python3 scripts/qmmm/run_qmmm_md.py 2PTC.pdb --libmopac build/libmopac.so \
    --qm-residues E:57:sc,E:102:sc,E:195:sc,I:15,I:16 --variants E:57=HID \
    --padding 1.0 --ron 10 --roff 12 \
    --distances E:195:OG-I:15:C,E:57:NE2-E:195:OG,E:57:HD1-E:102:OD2 \
    --steps 2000 --nve 400 --platform CUDA
```

## 56. Long-range QM–MM electrostatics on or off

By default the Mulliken charges of the QM atoms see all MM charges and their periodic images through PME. `--no-pme` keeps only the switched cut-off; `--cutoff-test` compares the forces on the QM atoms for several cut-offs on snapshots of the run.

```bash
# cut-off only
python3 scripts/qmmm/run_qmmm_md.py 2PTC.pdb --libmopac build/libmopac.so --qm-residues E:57:sc,E:102:sc,E:195:sc,I:15,I:16 --no-pme
# PME, with a force comparison against cut-offs of 8-24 A
python3 scripts/qmmm/run_qmmm_md.py 2PTC.pdb --libmopac build/libmopac.so --qm-residues E:57:sc,E:102:sc,E:195:sc,I:15,I:16 \
    --cutoff-test 8,12,16,20,24 --snapshots 8
```

## 57. QM/MM in your own OpenMM script

`add_qmmm` turns an OpenMM `System` into a QM/MM one: it switches off the MM terms inside the QM region, adds link atoms and the MOPAC force. Any OpenMM integrator, thermostat and reporter works with it.

```python
import sys; sys.path.insert(0, "scripts/qmmm")
import openmm as mm, openmm.app as app, openmm.unit as u
from openmm_mopac import add_qmmm

pdb = app.PDBFile("solvated.pdb")
ff = app.ForceField("amber14-all.xml", "amber14/tip3p.xml")
system = ff.createSystem(pdb.topology, nonbondedMethod=app.PME, nonbondedCutoff=1*u.nanometer,
                         constraints=app.HBonds)
qm_atoms = [a.index for a in pdb.topology.atoms() if a.residue.index in (1, 2)]
qmmm = add_qmmm(system, pdb.topology, pdb.positions, qm_atoms, qm_charge=0,
                libmopac="build/libmopac.so", ron=8.0, roff=10.0, tolerance=0.01)
integrator = mm.LangevinMiddleIntegrator(300*u.kelvin, 1/u.picosecond, 0.5*u.femtoseconds)
sim = app.Simulation(pdb.topology, system, integrator, mm.Platform.getPlatformByName("CUDA"))
sim.context.setPositions(pdb.positions)
sim.reporters.append(app.StateDataReporter("log.csv", 10, step=True, potentialEnergy=True, temperature=True))
sim.step(1000)
qmmm.close()
```

## 58. MM point charges from a file: MM_CHARGES

**New keyword.** Without OpenMM, a single MOPAC job can be embedded in point charges: one charge per line (`x y z q`, Å and e) in the file named by `MM_CHARGES`.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME 1SCF GRADIENTS MM_CHARGES="charges.txt" GEO_DAT="1UAO_opt.pdb"
Chignolin in point charges
```

`charges.txt`, for example (a TIP3P water 20 Å from the origin):
```
  20.0  0.0  0.0  -0.834
  20.6  0.8  0.0   0.417
  20.6 -0.8  0.0   0.417
```

<sub>Checked: runs with the CPU build of the main branch (November 2026).</sub>
