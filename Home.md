[![CI/build and test](https://github.com/stajichlab/Phyling/actions/workflows/build_and_test.yml/badge.svg)](https://github.com/stajichlab/Phyling/actions/workflows/build_and_test.yml)
[![Conda](https://anaconda.org/bioconda/phyling/badges/version.svg)](https://anaconda.org/bioconda/phyling)
[![Container](https://ghcr-badge.egpl.dev/stajichlab/phyling/latest_tag?trim=major&label=Image)](https://github.com/stajichlab/Phyling/pkgs/container/phyling)
[![DOI](https://img.shields.io/badge/DOI-10.1093/g3journal/jkag062-blue)](https://doi.org/10.1093/g3journal/jkag062)

**Phyling** is a fast, scalable, and user-friendly software pipeline for phylogenomic reconstruction of species phylogenies directly from protein-encoded or nucleotide genomic data.

Published in *G3: Genes&#124;Genomes&#124;Genetics*: [jkag062 (2026)](https://doi.org/10.1093/g3journal/jkag062).

---

## Key Features

- **Profile HMM Marker Identification**: Directly searches input protein/CDS sequences against pre-curated Hidden Markov Model (HMM) marker sets from the [BUSCO](https://busco-data.ezlab.org/v5/data/lineages/) database, bypassing expensive all-vs-all reciprocal best-hit searches.
- **Support for Protein & DNA Sequences**: Supports protein peptide sequences as well as DNA coding sequences (CDS). For CDS inputs, Phyling automatically translates DNA to protein for alignment and back-translates back to DNA to preserve nucleotide signal among closely related taxa.
- **Multithreaded & High Performance**: Powered by [PyHMMER](https://pyhmmer.readthedocs.io/), achieving massive speedups and significantly reduced memory usage when scaling to thousands of genomes.
- **Incremental Checkpointing**: Saves search and alignment checkpoints to avoid repeating HMM searches when adding or removing samples in iterative analyses.
- **Informativeness Filtering**: Integrates [PhyKIT](https://jlsteenwyk.com/PhyKIT/) to rank and select orthologs based on treeness/RCV (`toverr`) scores, reducing compositional bias and noise.
- **Flexible Tree Inferences**: Supports both **Consensus** (coalescence-based via [ASTER](https://github.com/chaoszhang/ASTER) / [ASTRAL](https://github.com/smirarab/ASTRAL)) and **Concatenation** (supermatrix-based) strategies, with partition model support ([IQ-TREE](http://www.iqtree.org/), [RAxML-NG](https://github.com/amkozlov/raxml-ng), [FastTree](https://github.com/morgannprice/fasttree)).

---

## Pipeline Flowchart

<p align="center">
  <img src="Phyling_flowchart_light.svg" alt="Phyling flowchart" width="800">
</p>

---

## Wiki Navigation

- **[Installation](Installation)** — How to install Phyling via Conda, Pixi, pip, source, or development environment, plus setting up `$PHYLING_DB`.
- **[Quick Start](Quick-Start)** — Walkthrough using the provided example peptide and CDS datasets.
- **Command Module Reference**:
  - **[Download](Download)** — Downloading and managing BUSCO HMM marker sets.
  - **[Align](Align)** — Running ortholog search, multithreading, CDS handling, and checkpoints.
  - **[Filter](Filter)** — Trimming & filtering alignments by treeness/RCV scores.
  - **[Tree](Tree)** — Building consensus and concatenated phylogenetic trees.
- **[Pipeline Architecture & Benchmarks](Pipeline-Architecture)** — Methodological breakdown and scaling performance.
- **[Nextflow Workflow](Nextflow-Workflow)** — Scalable HPC/cloud execution wrapper ([nf_phyling](https://github.com/stajichlab/nf_phyling)).
- **[Citation and References](Citation-and-References)** — Publication metadata and citations for underlying dependencies.
