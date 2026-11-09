Keywords that this version adds to MOPAC. Everything else is standard MOPAC; see the
[MOPAC manual](https://openmopac.net/Manual/index.html).

| Keyword | Meaning | Examples |
|---|---|---|
| `TEMPERATURE=n` | With `DRC`: start from Maxwell–Boltzmann velocities at n K (zero net momentum, kinetic energy exactly ½(3N−3)kT). Without a thermostat: NVE. Needs `DRC`. | [dynamics](Examples-molecular-dynamics), [solids](Examples-periodic-solids) |
| `BUSSI=n` | Bussi–Donadio–Parrinello stochastic velocity-rescaling thermostat at the `TEMPERATURE` value, coupling time n fs (`BUSSI` alone: 100 fs): NVT. Needs `TEMPERATURE`. | [dynamics](Examples-molecular-dynamics) |
| `SEED=n` | Seed of the random numbers of the velocities and the thermostat (default 20260925). | [dynamics](Examples-molecular-dynamics) |
| `TRUST` | Trust-region L-BFGS geometry optimizer; recommended with MOZYME. | [optimization](Examples-geometry-optimization) |
| `SWIG` | Smooth COSMO surface (switching/Gaussian, Lange and Herbert) with a consistent gradient; use with `EPS=`. | [implicit water](Examples-implicit-water) |
| `HB-SMOOTH` | Smooth angular terms in the PM6-DH+ / PM7 hydrogen-bond correction. | [optimization](Examples-geometry-optimization), [dynamics](Examples-molecular-dynamics) |
| `SMEAR=kT` | Fermi–Dirac occupations, kT in eV (`SMEAR` alone: 0.1); closed-shell RHF. The heat is the free energy E − TS. | [solids](Examples-periodic-solids) |
| `EDIIS` | Hybrid energy-DIIS / Pulay SCF with damping and an adaptive level shift (conventional SCF of molecules). Experimental: not part of the benchmarks, and on the graphene flake C₁₉₂H₃₈ it did not converge in 30 minutes where `PULAY` took 12 s. | — |
| `MM_CHARGES="file"` | QM/MM electrostatic embedding in point charges read from a file (`x y z q` per line, Å and e). | [QM/MM](Examples-QM-MM-with-OpenMM) |

Rules checked before the calculation: `TEMPERATURE` without `DRC` stops with `TEMPERATURE AND NO DRC`; `BUSSI`
without `TEMPERATURE` stops with `BUSSI AND NO TEMPERATURE`.

## Changed behaviour of existing keywords

- `SHIFT` for solids: the default level shift of solids is 20 eV with a few damped first iterations; `SHIFT=n` sets
  the shift and turns the damping off (`SHIFT=80` reproduces MOPAC 23.1.2).
- `FORCE`, `FORCETS`, `THERMO` with MOZYME converge every displaced SCF tightly.
- `DRC`, `IRC`: every step converges its SCF fully.
- `LET` also overrides the errors of the input chemistry check.

## Automatic input chemistry check

Not a keyword: every PDB-derived input is checked before the SCF, and errors stop the job (`LET` runs it anyway).

| Finding | Level |
|---|---|
| A group of several atoms on a crystallographic special position (`REMARK 375`) | error |
| An incomplete small group (SO4, PO4, NO3, EDO, GOL, ACT, FMT, DMS, MPD, TRS) | error |
| A formal charge of ±2 or more on H, B, C, N, O or F | error |
| Amino acid with missing side-chain atoms | warning |
| Atoms with partial occupancy | warning |
| All Arg/Lys/Asp/Glu/His neutral; sulfate/phosphate in acid form | warning |
