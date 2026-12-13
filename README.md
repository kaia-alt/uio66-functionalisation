# A computational screening workflow for MOF functionalisation for carbon capture

**Author: Kaia Håheimsnes**

Research code accompanying a master’s thesis on the computational generation, structural validation, energetic screening and CO₂ adsorption of functionalised UiO-66 metal–organic frameworks.

**Release status:** curated research source archive, prepared for public sharing. The original calculations have not been rerun; this is not a complete reproducibility package. Read [reproducibility notes](REPRODUCIBILITY_NOTES.md) before using the scripts.

## Workflow

| Step | Directory | Purpose |
| --- | --- | --- |
| 1 | [A_generation](A_generation/) | RDKit and MOFBuilder structure generation, adaptive sampling |
| 2 | [B_initial_validation](B_initial_validation/) | MOFChecker validation and database assembly |
| 3 | [C_relaxation](C_relaxation/) | Fixed-cell MACE/BFGS geometry relaxation |
| 4 | [D_post_relaxation_qc](D_post_relaxation_qc/) | Structural checks, merging and final classification |
| 5 | [E_energy](E_energy/) | Neutral linkers, reference energies, stoichiometric checks and ranking |
| 6 | [F_adsorption](F_adsorption/) | RASPA3 GCMC inputs, force field and adsorption extraction |
| 7 | [G_analysis](G_analysis/) | Statistics and figures |
| 8 | [H_hpc](H_hpc/) | SLURM scripts and environment preparation |

This public source collection contains the selected research workflow only. Superseded implementations, exploratory tests and duplicate Word listings are excluded; the methodological evolution is documented in the [reproducibility notes](REPRODUCIBILITY_NOTES.md). All historical production generation and validation batches are retained because their outputs inform subsequent batches. [NUMBERED_LISTINGS.csv](NUMBERED_LISTINGS.csv) maps sources to the thesis Methods/Results sections and records inputs and outputs. Listing IDs refer to the earlier A–H appendix scheme.

## Reported study results

The supplied thesis and terminal evidence report 1,895 generated structures, 673 initial PASS structures, 670 post-relaxation QC entries, 617 final PASS structures, and 612 composition-balanced structures in the substitution-energy ranking. Five COOH-bearing candidates were excluded for inconsistent stoichiometry. These are reported counts, not a fresh analysis; the first-batch coverage and original datasets still need verification.

## Getting started

1. Review [the environment guide](docs/ENVIRONMENT.md). Create a suitable Python environment and install RASPA3 separately if adsorption is needed. The original complete dependency lock and model checkpoint have not been supplied.
2. Follow [the workflow guide](docs/WORKFLOW.md) for local paths, HPC staging, input files and run order. Do not submit the historical array sizes without checking your lists.
3. Run `python tools/check_sources.py` for lightweight syntax and JSON checks (Bash must be available for shell checks). This does not execute the scientific scripts.

## Public-release changes

Personal account names, institutional project identifiers, absolute personal paths and an internal proxy were removed or replaced with environment variables. Raw terminal transcripts and the old Word appendix are intentionally not distributed; retain them privately. Scientific parameters and the selected source algorithms were not intentionally changed. See [PUBLICATION_NOTES.md](docs/PUBLICATION_NOTES.md) and [FILE_MANIFEST.csv](FILE_MANIFEST.csv) for provenance and checksums.

## Citation and reuse

Please cite **Kaia Håheimsnes — A computational screening workflow for MOF functionalisation for carbon capture** using GitHub’s “Cite this repository” feature or [CITATION.md](CITATION.md).

### Core upstream software

**MOFBuilder.** Li, C., & Ahlquist, M. S. G. (2026). MOFBuilder: automated end-to-end modeling of MOF dynamics for high-throughput screening. *npj Computational Materials, 12*, 156. [DOI](https://doi.org/10.1038/s41524-026-02086-x).

**MOFChecker.** Jin, X., Jablonka, K. M., Moubarak, E., Li, Y., & Smit, B. (2025). MOFChecker: a package for validating and correcting metal–organic framework (MOF) structures. *Digital Discovery, 4*(6), 1560–1569. [DOI](https://doi.org/10.1039/d5dd00109a).

These packages provide the upstream structure generation and validation functionality; the repository contains the research workflow built around them. Additional software and scientific references are listed in [REFERENCES.md](REFERENCES.md). No software licence has been selected on the author's behalf. Confirm rights to distribute the code and data and add an appropriate licence before inviting reuse. Third-party software, models and datasets remain subject to their own terms.
