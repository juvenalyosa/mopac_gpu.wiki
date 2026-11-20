MOPAC computes the QM region (PM7, MOZYME, with `HB-SMOOTH`) in the field of the MM charges; OpenMM does everything else (force field, water, constraints, integrator, thermostat, reporters). Requirements: OpenMM ≥ 8.4, NumPy, SciPy, optionally CuPy, and `build/libmopac.so` from the GPU build. Units in `run_qmmm_md.py`: `--padding` in nm, `--ron`/`--roff` in Å, `--dt` in fs. Details: [`docs/QMMM_OPENMM.md`](https://github.com/juvenalyosa/mopac_gpu/blob/main/docs/QMMM_OPENMM.md).

Defaults worth knowing:

- QM regions of up to 20 atoms (link atoms included) run MOPAC on the CPU, larger ones on the GPU; `MOPAC_FORCEGPU=1` sends small regions to the GPU too. For 10 QM atoms the CPU was faster (0.022 against 0.033 s per step on an A100 machine).
- All bonds inside the QM region are free: the force field's constraints between QM atoms are removed. Keep the default time step of 0.5 fs. `--qm-constraints` keeps the X–H constraints inside the QM region, as Amber's `qmshake=1` does; `--qm-free E:57:HD1` leaves chosen atoms free all the same.
- On the CUDA platform OpenMM runs in mixed precision (`--precision`); its default single precision made the energy drift by itself (+11 kJ/mol/ps for trypsin–BPTI with MM only).
- `--tolerance` is MOPAC's relative SCF criterion (default 0.01). For NVE or anything that needs energy conservation use 0.001: at 0.01 the forces are not exact derivatives of the energy and the total energy falls (trypsin–BPTI: −4 to −8 kJ/mol/ps).
- `--guess` (`previous`, `linear`, `aspc`) sets where each step's SCF starts; keep the default `previous` (the LMOs of the last step). The extrapolations halve the SCF iterations, but on the GPU they made the step slower and in NVE runs of trypsin–BPTI they heated the system in episodes (see the guide).

<!-- figures -->
<sub>Figures: calculations with the CPU build of v1.2.1-gpu, laptop (Intel Core i7-8850H), one core unless a caption says otherwise, or published numbers where the caption says so. Scripts: [`scripts/wiki_figures`](https://github.com/juvenalyosa/mopac_gpu/tree/main/scripts/wiki_figures).</sub>
<!-- /figures -->

## 53. A side chain as the QM region

`run_qmmm_md.py` adds hydrogens and a water box, equilibrates the MM system, cuts the QM region (here the side chain of residue 2, with a link atom on CA–CB) and runs NVT. This QM region is under 20 atoms, so MOPAC runs on the CPU; OpenMM still uses the GPU.

```bash
python3 scripts/qmmm/run_qmmm_md.py 1UAO_opt.pdb --libmopac build/libmopac.so \
    --qm-residues 2 --qm-sidechain --steps 1000 --dt 0.5 --platform CUDA
```

<sub>Checked: 10 steps plus 10 NVE steps with OpenMM 8.6.1 on its CPU platform (`--platform CPU --mm-equil-ps 0.2`) and the CPU library of release v1.2-gpu (commit `323b6076`); QM region 15 atoms + 1 link atom.</sub>

<!-- fig 53 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex53-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex53.png" alt="The QM region (thick, orange carbons), and the total energy of the whole system (3 992 atoms) in the NVE check: 200 NVT and 400 NVE steps with MOPAC and OpenMM on the CPU, default --tolerance 0.01" width="760">
</picture>

<sub>The QM region (thick, orange carbons), and the total energy of the whole system (3 992 atoms) in the NVE check: 200 NVT and 400 NVE steps with MOPAC and OpenMM on the CPU, default `--tolerance 0.01`. The driver reports a drift of 0.39 kJ/mol over the 400 steps and an rms deviation of 0.80 kJ/mol from a linear fit; `docs/QMMM_OPENMM.md` explains the sources and recommends 0.001 for NVE.</sub>
<!-- /fig 53 -->

## 54. A whole peptide as the QM region, with an NVE check

Residues 1–10 of chignolin (138 QM atoms, about 12 100 atoms in all; on the GPU: 0.031 s per 0.5-fs step on an A100 at `--tolerance 0.01`, commit `e6fddf48`). `--nve 400` adds 400 NVE steps at the end and reports the energy change; `--tolerance 0.001` makes that check meaningful (see the defaults above).

```bash
python3 scripts/qmmm/run_qmmm_md.py 1UAO_opt.pdb --libmopac build/libmopac.so \
    --qm-residues 1,2,3,4,5,6,7,8,9,10 --padding 2.5 --ron 6 --roff 8 \
    --tolerance 0.001 --steps 400 --nve 400 --platform CUDA
```

<!-- fig 54 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex54-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex54.png" alt="Whole peptide as QM region: total energy of the whole system (12 095 atoms) in the NVE check after 100 NVT steps, at --tolerance 0.001, MOPAC and OpenMM on the CPU" width="760">
</picture>

<sub>Whole peptide as QM region: total energy of the whole system (12 095 atoms) in the NVE check after 100 NVT steps, at `--tolerance 0.001`, MOPAC and OpenMM on the CPU. 200 steps are too few for a drift rate; the driver reports a change of 1.17 kJ/mol and an rms deviation of 1.48 kJ/mol from a linear fit.</sub>
<!-- /fig 54 -->

## 55. An enzyme active site with protonation states and distances

Trypsin–BPTI (PDB 2PTC): the side chains of the catalytic triad (`E:57:sc` = chain E, residue 57, side chain) and two residues of the inhibitor as QM region (54 atoms + 5 link atoms, about 46 900 atoms in all), His57 as HID, and three distances followed during the run. On an A100 a 0.5-fs step took 0.021 s at `--tolerance 0.01` and 0.027 s at 0.001 (commit `e6fddf48`): 1 ns in about 15 hours at 0.001.

```bash
wget https://files.rcsb.org/download/2PTC.pdb
python3 scripts/qmmm/run_qmmm_md.py 2PTC.pdb --libmopac build/libmopac.so \
    --qm-residues E:57:sc,E:102:sc,E:195:sc,I:15,I:16 --variants E:57=HID \
    --padding 1.0 --ron 10 --roff 12 --tolerance 0.001 \
    --distances E:195:OG-I:15:C,E:57:NE2-E:195:OG,E:57:HD1-E:102:OD2 \
    --steps 2000 --nve 400 --platform CUDA
```

<!-- fig 55 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex55-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex55.png" alt="The QM region in trypsin–BPTI (PDB 2PTC), and three distances with and without the long-range QM–MM term: means of three 5-ps replicas each" width="760">
</picture>

<sub>The QM region in trypsin–BPTI (PDB 2PTC), and three distances with and without the long-range QM–MM term: means of three 5-ps replicas each; numbers published in [`docs/QMMM_OPENMM.md`](https://github.com/juvenalyosa/mopac_gpu/blob/main/docs/QMMM_OPENMM.md).</sub>
<!-- /fig 55 -->

## 56. Long-range QM–MM electrostatics on or off

By default the Mulliken charges of the QM atoms see all MM charges and their periodic images through PME. `--no-pme` keeps only the switched cut-off; `--cutoff-test` compares the forces on the QM atoms for several cut-offs on snapshots of the run.

```bash
# cut-off only
python3 scripts/qmmm/run_qmmm_md.py 2PTC.pdb --libmopac build/libmopac.so --qm-residues E:57:sc,E:102:sc,E:195:sc,I:15,I:16 --no-pme
# PME, with a force comparison against cut-offs of 8-24 A
python3 scripts/qmmm/run_qmmm_md.py 2PTC.pdb --libmopac build/libmopac.so --qm-residues E:57:sc,E:102:sc,E:195:sc,I:15,I:16 \
    --cutoff-test 8,12,16,20,24 --snapshots 8
```

<!-- fig 56 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex56-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex56.png" alt="Forces on the QM atoms against the cut-off, without and with the long-range term (trypsin–BPTI, 8 snapshots, reference PME at 24 Å)" width="760">
</picture>

<sub>Forces on the QM atoms against the cut-off, without and with the long-range term (trypsin–BPTI, 8 snapshots, reference PME at 24 Å); numbers published in [`docs/QMMM_OPENMM.md`](https://github.com/juvenalyosa/mopac_gpu/blob/main/docs/QMMM_OPENMM.md).</sub>
<!-- /fig 56 -->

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

<!-- fig 57 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex57-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex57.png" alt="What add_qmmm does to an OpenMM system (scripts/qmmm/openmm_mopac.py)." width="760">
</picture>

<sub>What `add_qmmm` does to an OpenMM system (`scripts/qmmm/openmm_mopac.py`).</sub>
<!-- /fig 57 -->

## 58. MM point charges from a file: MM_CHARGES

**New keyword.** Without OpenMM, a single MOZYME job can be embedded in point charges: one charge per line (`x y z q`, Å and e) in the file named by `MM_CHARGES`. Only with `MOZYME`: without it the job stops with `MM_CHARGES AND NO MOZYME`. The output says how many charges were read (`QM/MM:        3 MM point charges, total charge      0.0000 from 'charges.txt'`); a header or comment line in the file ends the list. There is no cut-off and no periodic image, and COSMO does not screen the charges. Full description: [MM_CHARGES](New-keywords#mm_chargesfile).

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

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20); 3 charges read, `MM_GRAD` lines for each.</sub>

<!-- fig 58 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex58-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex58.png" alt="QM/MM electrostatic energy of chignolin with one TIP3P water as point charges at increasing distance (one job per distance)." width="760">
</picture>

<sub>QM/MM electrostatic energy of chignolin with one TIP3P water as point charges at increasing distance (one job per distance).</sub>
<!-- /fig 58 -->
