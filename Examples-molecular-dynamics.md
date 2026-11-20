`DRC` with the new keywords `TEMPERATURE=`, `BUSSI=` and `SEED=` gives NVE and NVT dynamics. MOPAC picks its own time step (about 0.1 fs when hydrogens move). The `ERROR` column of the DRC table is the integration error only, also in NVT: the energy exchanged with the thermostat is booked separately.

Trajectories of the GPU and the CPU drift apart after a few femtoseconds (small SCF differences grow, as in any chaotic dynamics); compare averages, not individual frames.

<!-- figures -->
<sub>Figures: calculations with the CPU build of v1.2.1-gpu, laptop (Intel Core i7-8850H), one core unless a caption says otherwise, or published numbers where the caption says so. Scripts: [`scripts/wiki_figures`](https://github.com/juvenalyosa/mopac_gpu/tree/main/scripts/wiki_figures).</sub>
<!-- /figures -->

## 26. NVE dynamics at 300 K: TEMPERATURE

**New keyword.** `TEMPERATURE=300` starts the dynamics (`DRC`) from Maxwell–Boltzmann velocities at 300 K, with zero net momentum and a kinetic energy of exactly ½(3N−3)kT. Without a thermostat the total energy is conserved (NVE). `T-PRIORITY=0.5` prints a row every 0.5 fs, `CYCLES=200` stops after 200 rows (100 fs); the trajectory is written to `<input>.xyz`.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME DRC TEMPERATURE=300 T-PRIORITY=0.5 CYCLES=200 GEO_DAT="1UAO_opt.pdb"
Chignolin, NVE at 300 K
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20), shortened to `CYCLES=4`.</sub>

<!-- fig 26 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex26-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex26.png" alt="NVE from 300 K, 60 fs (the input asks for 100): potential, kinetic and total energy on one scale, and the total alone, magnified: it stays within 0.23 kcal/mol (single-step jumps) while potential and kinetic energy exchange 75 kcal/mol." width="760">
</picture>

<sub>NVE from 300 K, 60 fs (the input asks for 100): potential, kinetic and total energy on one scale, and the total alone, magnified: it stays within 0.23 kcal/mol (single-step jumps) while potential and kinetic energy exchange 75 kcal/mol.</sub>
<!-- /fig 26 -->

## 27. NVT dynamics: BUSSI thermostat

**New keyword.** `BUSSI=100` keeps the temperature at 300 K with the stochastic velocity-rescaling thermostat of Bussi, Donadio and Parrinello (canonical ensemble), coupling time 100 fs. Every 50 integration steps the output prints the instantaneous and mean temperature and the energy exchanged with the bath (`ENERGY TO BATH`; positive: taken out of the system, negative: put in). Full description: [BUSSI](New-keywords#bussi-bussinnn).

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME DRC TEMPERATURE=300 BUSSI=100 T-PRIORITY=0.5 CYCLES=200 GEO_DAT="1UAO_opt.pdb"
Chignolin, NVT 300 K
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20), shortened to `CYCLES=4`.</sub>

<!-- fig 27 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex27-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex27.png" alt="NVT with BUSSI=100, 60 fs: temperature, and ENERGY TO BATH (negative: put into the system)." width="760">
</picture>

<sub>NVT with `BUSSI=100`, 60 fs: temperature, and `ENERGY TO BATH` (negative: put into the system).</sub>
<!-- /fig 27 -->

## 28. Equilibrate with a tight coupling first

From an energy minimum, half of the kinetic energy flows into potential energy in the first ~10 fs and the temperature falls to about T/2. A short coupling time (10 fs) brings it back quickly; then sample with a looser coupling or NVE.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME DRC TEMPERATURE=300 BUSSI=10 T-PRIORITY=0.5 CYCLES=100 GEO_DAT="1UAO_opt.pdb"
Chignolin, NVT equilibration
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20), shortened to `CYCLES=4`.</sub>

<!-- fig 28 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex28-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex28.png" alt="Temperature with BUSSI=10, BUSSI=100 and without thermostat, from the same optimized structure (60 fs each)." width="760">
</picture>

<sub>Temperature with `BUSSI=10`, `BUSSI=100` and without thermostat, from the same optimized structure (60 fs each).</sub>
<!-- /fig 28 -->

## 29. Reproducible velocities: SEED

**New keyword.** `SEED=n` fixes the random numbers of the starting velocities and of the thermostat. On the CPU the same seed gives the same trajectory; on the GPU the SCF is not bit-reproducible, so trajectories drift apart slowly.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME DRC TEMPERATURE=300 BUSSI=100 SEED=42 T-PRIORITY=0.5 CYCLES=200 GEO_DAT="1UAO_opt.pdb"
Chignolin, NVT, seed 42
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20), shortened to `CYCLES=4`.</sub>

<!-- fig 29 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex29-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex29.png" alt="Two runs with SEED=42, identical on the CPU (the curves coincide), and one with SEED=43" width="760">
</picture>

<sub>Two runs with `SEED=42`, identical on the CPU (the curves coincide), and one with `SEED=43`; 30 fs.</sub>
<!-- /fig 29 -->

## 30. Independent replicas

Run the same input with different seeds for independent trajectories (one input file each).

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME DRC TEMPERATURE=300 BUSSI=100 SEED=1 T-PRIORITY=0.5 CYCLES=200 GEO_DAT="1UAO_opt.pdb"
Replica 1
```

Replicas 2 and 3: the same with `SEED=2` and `SEED=3`.

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20), shortened to `CYCLES=4`.</sub>

<!-- fig 30 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex30-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex30.png" alt="Three seeds, 30 fs: temperature and potential energy." width="760">
</picture>

<sub>Three seeds, 30 fs: temperature and potential energy.</sub>
<!-- /fig 30 -->

## 31. Dynamics in implicit water

NVT with COSMO; `SWIG` keeps the energy smooth as the surface changes, `HB-SMOOTH` does the same for the hydrogen-bond correction.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME EPS=78.4 SWIG HB-SMOOTH DRC TEMPERATURE=310 BUSSI=100 SEED=7 T-PRIORITY=1 CYCLES=500 GEO_DAT="1UAO_opt.pdb"
Chignolin in water at 310 K
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20), shortened to `CYCLES=3`.</sub>

<!-- fig 31 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex31-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex31.png" alt="In water at 310 K (BUSSI=100), 30 fs: temperature and the integration error." width="760">
</picture>

<sub>In water at 310 K (`BUSSI=100`), 30 fs: temperature and the integration error.</sub>
<!-- /fig 31 -->

## 32. Heating in stages

Several short NVT runs at rising temperature, each from the last frame of the previous one (`last_frame_pdb` in `scripts/mozyme_md_workflow.py` writes it as a PDB). The first stage:

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME DRC TEMPERATURE=100 BUSSI=20 T-PRIORITY=0.5 CYCLES=100 GEO_DAT="1UAO_opt.pdb"
Heating, 100 K
```

Then `TEMPERATURE=200` and `TEMPERATURE=300`, each with `GEO_DAT` pointing at the last frame of the stage before.

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20), shortened to `CYCLES=4`.</sub>

<!-- fig 32 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex32-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex32.png" alt="Three heating stages of 20 fs, each started from the last frame of the one before." width="760">
</picture>

<sub>Three heating stages of 20 fs, each started from the last frame of the one before.</sub>
<!-- /fig 32 -->

## 33. Classic DRC with a kinetic energy

Without `TEMPERATURE`, `DRC` behaves as in standard MOPAC; `KINETIC=20` adds 20 kcal/mol along the initial gradient.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1UAO_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1UAO_opt.pdb)

```
PM7 MOZYME DRC KINETIC=20 T-PRIORITY=0.5 CYCLES=40 GEO_DAT="1UAO_opt.pdb"
Chignolin, classic DRC
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20), shortened to `CYCLES=4`.</sub>

<!-- fig 33 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex33-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex33.png" alt="KINETIC=20: the atoms start at rest" width="760">
</picture>

<sub>`KINETIC=20`: the atoms start at rest; the 20 kcal/mol are added once the kinetic energy has reached 0.2 kcal/mol.</sub>
<!-- /fig 33 -->

## 34. Dynamics of a larger protein

Crambin NVE: 0.27 s per step on an A100 against 11 s on one CPU core; 1 ps (about 10 000 steps of ~0.1 fs) takes about 45 minutes on the GPU.

Copy next to the input: [`tests/data/mozyme_gpu_reference/1CRN_opt.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/tests/data/mozyme_gpu_reference/1CRN_opt.pdb)

```
PM7 MOZYME DRC TEMPERATURE=300 SEED=11 T-PRIORITY=0.5 CYCLES=200 GEO_DAT="1CRN_opt.pdb"
Crambin, NVE 300 K
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20), shortened to `CYCLES=2`.</sub>

<!-- fig 34 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex34-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex34.png" alt="Crambin, NVE at 300 K, the first 2.5 fs (the input asks for 100): total and kinetic energy." width="760">
</picture>

<sub>Crambin, NVE at 300 K, the first 2.5 fs (the input asks for 100): total and kinetic energy.</sub>
<!-- /fig 34 -->
