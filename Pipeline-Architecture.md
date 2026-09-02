# Pipeline Architecture & Benchmarks

This page details the underlying methodology, algorithmic design, and benchmark performance of **Phyling**, as published in *G3: Genes&#124;Genomes&#124;Genetics* (DOI: [10.1093/g3journal/jkag062](https://doi.org/10.1093/g3journal/jkag062)).

---

## Background & Motivation

Phylogenomic species tree reconstruction traditionally relies on identifying orthologous gene families across target genomes. Established tools like **OrthoFinder** rely on all-vs-all reciprocal best-hit (RBH) sequence comparisons. 

While accurate, all-vs-all blast/diamond searches scale **quadratically ($O(N^2)$)** with the number of input species ($N$). As genomic datasets grow to hundreds or thousands of species, RBH approaches become computationally prohibitive in terms of CPU hours and memory usage.

**Phyling** resolves this scalability bottleneck by adopting a **Profile HMM Marker Search** paradigm:

```
Traditional RBH (OrthoFinder):   Species A ◄── All-vs-All ──► Species B   [O(N²) Complexity]

Phyling Profile HMM Search:       Species A/B/C/D ──► BUSCO HMM Set        [O(N) Complexity]
```

By searching input proteomes directly against pre-curated single-copy ortholog HMM profiles from the [BUSCO database](https://busco-data.ezlab.org/v5/data/lineages/), search time scales **linearly ($O(N)$)** with sample count.

---

## Methodological Comparison

| Feature / Metric | **Phyling** | **OrthoFinder** | **GToTree** |
| :--- | :--- | :--- | :--- |
| **Search Paradigm** | Profile HMM Search (BUSCO v5) | Reciprocal Best Hit (Diamond/BLAST) | Profile HMM Search (HMMER3) |
| **Computational Complexity** | **$O(N)$** (Linear) | $O(N^2)$ (Quadratic) | $O(N)$ (Linear) |
| **HMM Search Acceleration** | **PyHMMER** (C-level binding) | N/A | External HMMER binaries |
| **CDS DNA Back-translation** | **Yes** (Native auto-translate & back-translate) | No (Protein only) | Partial |
| **Ortholog Informativeness** | **Yes** (PhyKIT Treeness/RCV ranking) | No | No |
| **Tree Construction Modes** | **Consensus & Concatenation** (Partitioned & Unpartitioned) | Concatenation / Species Tree | Concatenation |
| **Incremental Checkpoints** | **Yes** (Add/remove genomes without full re-search) | No | No |

---

## Benchmark Highlights & Performance

In extensive comparative benchmarks against OrthoFinder and GToTree across fungal and eukaryotic genomic datasets:

1. **Runtime Efficiency**: Phyling completes ortholog extraction and tree construction substantially faster than OrthoFinder, achieving an order-of-magnitude reduction in total CPU time.
2. **Memory Footprint**: By utilizing PyHMMER in-memory search structures, memory usage remains lightweight even when scaling to large proteomic datasets.
3. **Topology Accuracy & Congruence**: Phylogenetic trees constructed by Phyling exhibit high topological congruence with trees derived from full OrthoFinder orthogroups, confirming that curated BUSCO profile HMMs effectively capture core phylogenomic signal.

---

## Modular Pipeline Breakdown

```mermaid
flowchart TD
    subgraph AlignMod ["Align Module"]
        InputData{"Input Data Type"}
        InputData -- "DNA CDS" --> Translate["Translate CDS to Protein"]
        InputData -- "Protein" --> HMMSearch
        Translate --> HMMSearch["Profile HMM Search via PyHMMER"]
        HMMSearch --> MSA["Multiple Sequence Alignment (hmmalign / muscle)"]
        MSA --> IsCDS{"Was Input CDS?"}
        IsCDS -- "Yes" --> BackTranslate["Back-Translate Protein MSA to DNA"]
        IsCDS -- "No" --> OutputMSA
        BackTranslate --> OutputMSA["Generate MSA (.mfa) & Checkpoint File"]
    end

    OutputMSA --> F1

    subgraph FilterMod ["Filter Module"]
        F1["Compute Treeness & RCV via PhyKIT"] --> F2["Rank Markers by toverr = Treeness / RCV"]
        F2 --> F3["Select Top N Informative Markers"]
    end

    F3 --> Strategy

    subgraph TreeMod ["Tree Module"]
        Strategy{"Tree Strategy"} -- "Default" --> GeneTrees["Build Individual Gene Trees (FastTree)"]
        GeneTrees --> Consensus["Consensus Analysis (ASTER / ASTRAL)"]
        
        Strategy -- "-c / --concat" --> Concat["Concatenate Alignments to Supermatrix"]
        Concat --> ConcatTree["Infer Supermatrix Tree (FastTree / IQ-TREE / RAxML-NG)"]
        ConcatTree -- "-p / --partition" --> Partition["Partitioned Analysis & ModelFinder"]
    end

    Consensus --> FinalTree["Final Species Tree (.nwk & figure)"]
    ConcatTree --> FinalTree
    Partition --> FinalTree
```
