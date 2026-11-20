MOZYME needs every hydrogen atom and a sound Lewis structure. MOPAC adds hydrogens itself, and an automatic check stops inputs with broken groups before the SCF.

<!-- figures -->
<sub>Figures: calculations with the CPU build of v1.2.1-gpu, laptop (Intel Core i7-8850H), one core unless a caption says otherwise, or published numbers where the caption says so. Scripts: [`scripts/wiki_figures`](https://github.com/juvenalyosa/mopac_gpu/tree/main/scripts/wiki_figures).</sub>
<!-- /figures -->

## 10. Add hydrogens to a PDB file (neutral groups)

Crystal structures have no hydrogens; MOPAC adds them. `0SCF` stops after the preparation and `PDBOUT` writes the result as a PDB file (`<input>.pdb`). Remove waters and alternate conformations first.

Copy next to the input: [`benchmarks/publication_inputs/pdb_clean/protein_crambin_1crn.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/benchmarks/publication_inputs/pdb_clean/protein_crambin_1crn.pdb)

```
PM7 ADD-H PDBOUT NEWPDB 0SCF GEO-OK GEO_DAT="protein_crambin_1crn.pdb"
Add hydrogens to crambin
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20).</sub>

<!-- fig 10 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex10-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex10.png" alt="Crambin before and after ADD-H." width="760">
</picture>

<sub>Crambin before and after `ADD-H`.</sub>
<!-- /fig 10 -->

## 11. Add hydrogens with charged groups (pH ≈ 7)

`SITE=(IONIZE)` protonates Arg/Lys, deprotonates Asp/Glu and the termini. The protein then carries a net charge; MOZYME computes it from the Lewis structure and reports it.

Copy next to the input: [`benchmarks/publication_inputs/pdb_clean/protein_crambin_1crn.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/benchmarks/publication_inputs/pdb_clean/protein_crambin_1crn.pdb)

```
PM7 ADD-H SITE=(IONIZE) PDBOUT NEWPDB 0SCF GEO-OK GEO_DAT="protein_crambin_1crn.pdb"
Add hydrogens to crambin, pH 7
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20).</sub>

<!-- fig 11 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex11-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex11.png" alt="The sites that SITE=(IONIZE) changed in crambin, as listed in the output (Changes in Ionization caused by keyword SITE)." width="760">
</picture>

<sub>The sites that `SITE=(IONIZE)` changed in crambin, as listed in the output (*Changes in Ionization caused by keyword SITE*).</sub>
<!-- /fig 11 -->

## 12. The input chemistry check stops a broken structure

PDB entry 1G6X has half sulfate groups on a symmetry axis. The check reports them as errors and stops the job before the SCF; the report is in the output.

Copy next to the input: [`benchmarks/publication_inputs/mop/protein_1g6x.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/benchmarks/publication_inputs/mop/protein_1g6x.pdb)

```
PM7 ADD-H PDBOUT NEWPDB 0SCF GEO-OK GEO_DAT="protein_1g6x.pdb"
BPTI 1G6X with its sulfates
```

<sub>Checked: the CPU build of release v1.2-gpu (commit `323b6076`) stops this job with the chemistry-check report.</sub>

<!-- fig 12 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex12-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex12.png" alt="The sulfate groups of 1G6X (grey) and the two incomplete ones that the input chemistry check reports (red)." width="760">
</picture>

<sub>The sulfate groups of 1G6X (grey) and the two incomplete ones that the input chemistry check reports (red).</sub>
<!-- /fig 12 -->

## 13. Run anyway with LET

`LET` (a standard MOPAC keyword) runs despite the errors; the report stays in the output. Prefer fixing the PDB: in 1G6X the half sulfates made the SCF take 112 iterations instead of 29.

Copy next to the input: [`benchmarks/publication_inputs/mop/protein_1g6x.pdb`](https://github.com/juvenalyosa/mopac_gpu/blob/main/benchmarks/publication_inputs/mop/protein_1g6x.pdb)

```
PM7 ADD-H PDBOUT NEWPDB 0SCF GEO-OK LET GEO_DAT="protein_1g6x.pdb"
BPTI 1G6X, check overridden
```

<sub>Checked: runs with the CPU build of release v1.2-gpu (commit `323b6076`, 2026-11-20).</sub>

<!-- fig 13 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex13-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex13.png" alt="SCF of 1G6X (MOZYME, PM7) with the two half sulfates, run with LET, and with them removed: energy change per iteration" width="760">
</picture>

<sub>SCF of 1G6X (MOZYME, PM7) with the two half sulfates, run with `LET`, and with them removed: energy change per iteration. These are CPU runs; the README's 112 and 29 iterations are from GPU runs.</sub>
<!-- /fig 13 -->

## 14. Prepare, optimize and run dynamics from a PDB file (Python)

`scripts/mozyme_md_workflow.py` downloads nothing; give it a PDB file. It removes waters and alternate conformations, adds hydrogens, optimizes, and runs NVT and NVE, printing one summary line per stage.

```bash
wget https://files.rcsb.org/download/1CRN.pdb
python3 scripts/mozyme_md_workflow.py build/mopac 1CRN.pdb --work-dir crambin_md \
    --temperature 300 --opt-cycles 100 --nvt-points 200 --nve-points 200
# --eps 78.4 for implicit water, --ionize for pH-7 protonation
```

<!-- fig 14 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex14-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/juvenalyosa/mopac_gpu/images/ex14.png" alt="scripts/mozyme_md_workflow.py on chignolin with hydrogens added to its heavy atoms: 30 optimization cycles, then 60 NVT and 60 NVE points (shorter than the command above)" width="760">
</picture>

<sub>`scripts/mozyme_md_workflow.py` on chignolin with hydrogens added to its heavy atoms: 30 optimization cycles, then 60 NVT and 60 NVE points (shorter than the command above). In NVE the total energy stays within 0.012 kcal/mol while potential and kinetic energy exchange 36 kcal/mol (largest integration `ERROR` 0.010).</sub>
<!-- /fig 14 -->
