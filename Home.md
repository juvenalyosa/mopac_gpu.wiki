<p align="center"><img src="https://raw.githubusercontent.com/juvenalyosa/mopac_gpu/main/logo/barranquilla_mopac_logo.svg" alt="Barranquilla MOPAC GPU" width="460"></p>

**Barranquilla MOPAC** runs MOPAC's linear-scaling MOZYME method, the SCF of periodic solids, and QM/MM dynamics with
OpenMM on NVIDIA GPUs. Inputs do not change: a MOZYME job uses the GPU by itself, and `NOGPU` gives the CPU code path
of the same program.

This wiki is a collection of 65 worked examples, most of them with the keywords that this version adds
(`TEMPERATURE=`, `BUSSI=`, `SEED=`, `TRUST`, `SWIG`, `HB-SMOOTH`, `SMEAR`, `MM_CHARGES=`), and a reference of those
keywords in the manner of the MOPAC manual. Inputs marked *Checked* were run again with the CPU build of release
v1.2-gpu (commit `323b6076`) on 2026-11-20, most of them shortened as the note says; the GPU gives the same results to
the precision of the SCF criterion, faster.

- New here: [Installation](Installation), then [getting started](Examples-getting-started).
- [Running on the GPU](Running-on-the-GPU): what runs where, environment variables, what the output says.
- [New keywords](New-keywords): every keyword that is not in the MOPAC manual, described as the manual does, and the existing keywords whose behaviour changed.
- [Troubleshooting](Troubleshooting).
- Performance, accuracy and limits: the [README](https://github.com/juvenalyosa/mopac_gpu#readme).
- Try it without a GPU of your own: [Google Colab notebook](https://colab.research.google.com/github/juvenalyosa/mopac_gpu/blob/main/colab/mozyme_md_colab.ipynb).

## All examples

**[Getting started](Examples-getting-started)**

1. Single-point energy of a protein
2. The same job on the CPU, for comparison
3. Energy and gradient
4. A tight SCF criterion
5. A larger protein
6. DNA
7. Another semiempirical method
8. AM1 for a quick look
9. Water: a large cluster from a script

**[Preparing structures](Examples-preparing-structures)**

10. Add hydrogens to a PDB file (neutral groups)
11. Add hydrogens with charged groups (pH ≈ 7)
12. The input chemistry check stops a broken structure
13. Run anyway with LET
14. Prepare, optimize and run dynamics from a PDB file (Python)

**[Implicit water](Examples-implicit-water)**

15. Single point in water (COSMO)
16. Smooth COSMO surface: SWIG
17. Optimization in water
18. Optimization in water with PM6-D3H4
19. DNA in water

**[Geometry optimization](Examples-geometry-optimization)**

20. Optimization with the trust-region optimizer: TRUST
21. Stop at a gradient norm
22. Smooth hydrogen bonds: HB-SMOOTH
23. Continue an optimization that hit the cycle limit
24. Write the final geometry as a PDB file
25. Optimize part of a protein

**[Molecular dynamics](Examples-molecular-dynamics)**

26. NVE dynamics at 300 K: TEMPERATURE
27. NVT dynamics: BUSSI thermostat
28. Equilibrate with a tight coupling first
29. Reproducible velocities: SEED
30. Independent replicas
31. Dynamics in implicit water
32. Heating in stages
33. Classic DRC with a kinetic energy
34. Dynamics of a larger protein

**[Vibrations and thermochemistry](Examples-vibrations-and-thermochemistry)**

35. Vibrational frequencies and thermochemistry of a protein
36. Frequencies over several GPU processes
37. Frequencies of part of a protein: FORCETS

**[Periodic solids](Examples-periodic-solids)**

38. Single point of a crystal
39. Force the GPU for a small cell
40. A two-dimensional layer
41. A metal or small-gap solid: SMEAR
42. Accurate gradients of a solid: PRECISE
43. Relax the atoms in a fixed cell
44. Γ-point vibrations of a crystal
45. Dynamics of a crystal
46. The SCF of MOPAC 23.1.2 for solids: SHIFT=80
47. A molecular crystal with MOZYME
48. Turn the pseudo-diagonalization off

**[Conventional scf of large molecules](Examples-conventional-SCF-of-large-molecules)**

49. A large molecule without MOZYME
50. An open-shell molecule: UHF
51. Half-electron C.I. with analytic gradient
52. Bond orders and valences: BONDS

**[Qm/mm with openmm](Examples-QM-MM-with-OpenMM)**

53. A side chain as the QM region
54. A whole peptide as the QM region, with an NVE check
55. An enzyme active site with protonation states and distances
56. Long-range QM–MM electrostatics on or off
57. QM/MM in your own OpenMM script
58. MM point charges from a file: MM_CHARGES
59. An enzyme reaction: attack of Ser195 on the substrate in trypsin

**[Running, checking and benchmarking](Examples-running-checking-and-benchmarking)**

60. Check the installation
61. Check the solids path
62. Check the QM/MM long-range electrostatics
63. Where did the time go: TIMES and MOPAC_GPU_PROFILE
64. Show which GPU is used
65. Run the benchmark suite

