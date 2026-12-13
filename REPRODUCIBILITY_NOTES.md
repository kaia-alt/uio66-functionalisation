# Reproducibility notes and missing evidence

The thesis and supplied job logs describe 1,895 generated structures; 673 initial PASS; 670 usable relaxation/QC entries; 617 final PASS, 34 WARN, 19 FAIL; 612 stoichiometrically balanced energy entries. These counts are reported evidence, not a new analysis of the underlying data.

| Item | What is available | Still required for an independent rerun |
|---|---|---|
| Initial library | A and B source files; G.1 normalisation formula | Historical `batch_501_1000/logs/normalized_substituent_rates.csv` and its generating command or original input snapshot. Do not replace with the final all-library rates. Original build/validation/library CSVs and CIFs; verify the first-50 inclusion and IDs 51–100. |
| Master database | B.9–B.12; six-batch collector B.11 | The original master and final `uio66_all_results.csv`; B.11 omits the initial 50-entry library. Earlier libraries can have different columns; verify group/pattern coverage and the 1,895 denominator. |
| Relaxation | C.1/C.2; H.3/H.4 | `cif_files.txt`, original sbatch array range, input/relaxed CIFs, trajectories, logs and reference outputs. No explicit model argument in source. |
| QC | D.1–D.4, H.5/H.6 | `relaxed_files.txt`, original 50 result CSVs and final QC CSV. D.2 does not verify unique task IDs or all expected task files. D.4 updates the CSV, not the previously created symlinks. |
| Linker generation and energy | E.1–E.8; H.7–H.10; supplied job log evidence | Original PASS lists, `pass_linkers.txt`, linker manifest, XYZs, energy JSON files, final ranked CSV and convergence summary. H.7 originally reads the uncorrected list; reconcile actual list used. E.8 does not itself reject unconverged linker JSONs. |
| Adsorption | F.1–F.10; supplied force-field additions and parsers | Original `CO2.json` and definition resolution, exact RASPA3 version and final seed/default settings; full `frameworks.txt`, `mono_frameworks.txt`, amine selection list, pristine job including 5/10 bar and 1.5 bar reference, output files and final isotherm tables. 104+88 tasks represent 13+11 entries, not proof of 28 distinct variants; earlier 144-task amine job reported but full original file not in the mounted sources. Confirm all selected elements have force-field types. |
| Results and figures | G.1–G.7; reported statistics | Exact scripts/data for Figures 11–14 (pristine, amine and mono plots), element-specific relaxation displacements and other unprovided QC summaries/visualisation/supercell scripts. Verify comparison data against cited source Liang and Kang (2026). |
| Software | H.1/H.2; thesis states mace-torch 0.3.16 and MACE-MPA-0 medium | Original `requirements.txt`, package freeze, Python/ASE/RDKit/MOFBuilder/MOFChecker/Pymatgen/PyTorch/RASPA3 versions, model checkpoint identity or log, environment and original submission logs. |

## Documented methodological changes
- Initial non-porous structures: early single-file validator treated them as FAIL; subsequent batch validators record REVIEW. Only PASS is selected. Some validation routines treat a failed disconnected-component query as empty; this is a limitation of the original code.
- Generation: later batches change the sampling priorities, pattern weights and exploration/exploitation settings; the last batch uses historical group weights with a positive floor, not a blacklist.
- Relaxation: supplied `sed` edits change H.3 from 1 h and 4 GB per CPU to 2 h and 2 GB per CPU; eight CPUs per task remain unchanged. No explicit array range in that script.
- QC: early absolute overlap cutoff 0.70 Å; comprehensive QC uses 0.60 Å and covalent radius ratios, Zr–O retention and Zr–Zr deformation. Large displacement flags first downgraded then excluded from status decisions, but retained diagnostically. Superseded QC implementations are excluded from this curated public edition; D.1–D.4 record the selected workflow.
- Energetics: matched MOFBuilder pristine relaxed reference replaces the preliminary reference file/key; atom composition ratios infer n. Five COOH-bearing candidates are excluded because composition differences are inconsistent. First job writes valid results then exits 1; final exclusion-report patch makes it exit normally. The particular mismatch mechanism was not independently established from original geometries.
- Adsorption: atom labels standardised to elements, force field expanded from Zr/O/C/H/N to F/S/Cl. `ChargeMethod: None` and CO₂ charge entries are preserved, without claiming a different electrostatic method. The preliminary force field and ideal fugacity are screening assumptions.

## Source caution
The final code transcriptions are not substitutes for byte-identical cluster copies. Some earlier chat-only exploratory code and plotting snippets are not retained as complete files; the main versions are included; original transcripts are retained privately and omitted from this public package. No missing data files or scientific results have been invented.
