**The output says `status=fallback_cpu`.** The CPU code finished that SCF; the result is correct, only slower.
The reason is on the same line. Frequent causes: an SCF that does not converge within its iteration budget, or, in
dense covalent solids with `MOZYME`, localized orbitals larger than the device limit (`lmo_extent`); use the
conventional SCF (no `MOZYME`) for oxides, silicon and similar.

**GPU and CPU heats differ by more than 0.05 kcal/mol.** At the default SCF criterion large proteins can differ by
a few tenths (adenylate kinase: 0.41 kcal/mol in the benchmarks). Rerun both with `SCFCRT=1.D-6`.

**The job stops after `INPUT CHEMISTRY CHECK`.** The structure has a broken group; the report names it. Fix the PDB
(remove the fragment or complete it); `LET` runs anyway.

**`COMPUTED CHARGE ON SYSTEM` is not what I expected.** MOZYME derives the charge from the Lewis structure of the
hydrogenated structure. Check the protonation (`ADD-H SITE=(IONIZE)` for pH 7) and give `CHARGE=` if needed.

**The temperature falls to about half at the start of NVT.** Expected from an energy minimum (equipartition). Use a
short coupling first (`BUSSI=10`), then a longer one or NVE.

**A solid needs thousands of SCF iterations (graphene).** Try `SMEAR=0.1` for a metal or small-gap cell, and check
the result with a tight criterion. Some cells have more than one SCF solution; compare heats and HOMO–LUMO gaps.

**QM/MM: "box too small".** The box must hold the QM region plus `--roff` on every side; with PME
the box edge must be at least 2 × (QM radius + 13 Å); increase `--padding` (nm).

**Out of device memory.** Check `nvidia-smi`; other processes may hold memory. Very large systems need a 40- or
80-GB card (21 156 atoms used 28.6 GiB).

**Something else.** Open an issue with the input, the output and the GPU model:
<https://github.com/juvenalyosa/mopac_gpu/issues>.
