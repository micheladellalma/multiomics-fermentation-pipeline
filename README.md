# multiomics-fermentation-pipeline

## Overview

How do microbial communities and their functional potential change during spontaneous fermentation, and how are these changes associated with metabolite profiles?

This repository contains a bioinformatics workflow developed during my MSc thesis to investigate microbial community dynamics during the spontaneous fermentation of picolit grapes.

The pipeline integrates shotgun metagenomics and untargeted metabolomics to characterize microbial succession, functional potential and associations between microbial taxa, metabolic pathways and metabolites across fermentation stages.

The workflow was developed using R, Python and Bash and
contributed to a first-author publication in
[Frontiers in Microbiology (2026)](https://doi.org/10.3389/fmicb.2026.1857803).

Below is an image illustrating the initial inputs and the final table used to construct the network:

<img width="781" height="269" alt="Screenshot 2025-12-04 at 09 24 06" src="https://github.com/user-attachments/assets/f35888dc-a37d-4a38-b31c-4adb3bd992b1" />

## :twisted_rightwards_arrows: Workflow overview
In reality in the middle, there are many more steps...
summarized in the following diagram:

<img width="522" height="428" alt="image" src="https://github.com/user-attachments/assets/bbdd70b6-1845-47d0-ad18-c287a8691ca0" />


Among the different steps of the pipeline:

1. **Preprocessing** of the data
2. **Taxonomic classification** and **differential abundance** of taxa between time points
3. **Discovering** of the **pathways** potentially expressed and definition of the pathways enriched for each time point
4. **Metabolites classification** into chemical groups and search for enriched metabolites per time point
5. **Integration** of all the data and **Network analysis**

<img width="349" height="208" alt="image" src="https://github.com/user-attachments/assets/a84b81d0-b2aa-49e6-b27c-e444886931e1" />

## :inbox_tray: :outbox_tray: Pipeline Inputs, Outputs and Dependencies
**:inbox_tray: Input**
- pair-end FASTQ files
- metadata table
- metabolomics tables
- reference databases when needed

**:outbox_tray: Output**
- taxonomic abundance tables
- KEGG/COG aggregated tables
- diversity plots
- differential abundance results
- correlation and network objects/figures

**:toolbox: Software/dependencies**
- FastQC
- MultiQC
- KneadData
- Kraken2 + Braken
- MEGAHIT
- Prodigal
- CD-HIT
- eggNOG-mapper
- R (vegan, phyloseq, clusterProfiler)
- Python
- Bash

## :gear: How to use
The pipeline is controlled by a master script that orchestrates all analysis steps.

Before running the workflow, users must:
- specify the input files within the master script
- create the required directory structure starting from the working directory.

Detailed instructions for directory organization and input parameters are provided directly in the master script before each command.

## 🗃️ Repository structure
- /scripts folder contains only executable codes from the command line.
- /notebook folder contains Rmd and Jupyter analysis with descriptive parts and figures.
- /example_data folder contains all the data. (available only in the private version of this repository)
- /results

## :key: Key analysis implemented
- taxonomic profiling of bacterial and fungal communities
- functional pathway reconstruction from metagenomic data
- integration of taxonomic, functional, and metabolic layers
- diversity, ordination, and differential abundance analyses
- microbial-metabolite-pathway network reconstruction

## Citation

This workflow was developed as part of the research
published in Frontiers in Microbiology.

If you use this workflow or build upon this research,
please cite the associated publication.

Dell'Alma et al. (2026).
Frontiers in Microbiology, 17, 1857803.

DOI: https://doi.org/10.3389/fmicb.2026.1857803
