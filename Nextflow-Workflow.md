# Nextflow Workflow (nf_phyling)

For high-throughput execution across large genomic cohorts, high-performance computing (HPC) clusters, or cloud infrastructure, the Phyling pipeline is wrapped in a dedicated Nextflow workflow: **[nf_phyling](https://github.com/stajichlab/nf_phyling)**.

---

## Overview

**`nf_phyling`** automates the end-to-end execution of Phyling modules (`download`, `align`, `filter`, `tree`) using [Nextflow](https://www.nextflow.io/). It handles data parallelization, resource management, dependency containerization, and HPC scheduler submission automatically.

### Key Features

- **HPC & Cloud Ready**: Out-of-the-box support for SLURM, SGE, LSF, PBS/Torque, and AWS Batch.
- **Containerized Execution**: Native support for **Docker**, **Singularity**, **Apptainer**, and **Conda/Mamba** profiles for 100% reproducible environments.
- **Parallel Processing**: Automatically shards HMM search and alignment tasks across cluster compute nodes to maximize throughput.
- **Resumable Pipelines**: Nextflow's `-resume` capability ensures failed or interrupted cluster runs pick up right where they left off.

---

## Quick Start

### Prerequisites

Ensure [Nextflow](https://www.nextflow.io/) (v21.04+) and either Docker, Singularity, or Conda are installed on your system.

### Running the Workflow

To run `nf_phyling` directly from GitHub:

```sh
nextflow run stajichlab/nf_phyling \
  --input "/path/to/fasta/*.fasta.gz" \
  --markerset fungi_odb10 \
  --top_n 20 \
  -profile conda
```

### Common Configuration Profiles (`-profile`)

| Profile | Description |
| :--- | :--- |
| `conda` | Uses Conda to resolve software dependencies automatically. |
| `singularity` | Uses pre-built Singularity containers for HPC environments. |
| `docker` | Uses Docker containers for desktop or cloud execution. |
| `slurm` | Submits jobs directly to a SLURM cluster workload manager. |

---

## Repository Links

- **GitHub Repository**: [stajichlab/nf_phyling](https://github.com/stajichlab/nf_phyling)
- **Issue Tracker**: [stajichlab/nf_phyling/issues](https://github.com/stajichlab/nf_phyling/issues)
