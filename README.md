# The Metagenome of Black Band Disease

**Author:** Christo Potteparambil Nijo  
**Subject:** MB5370 – Techniques in Marine Science 1  
**Module:** Marine Genomics – Workshop 4  
**Institution:** James Cook University

## Project Overview

This project explores the microbial community associated with
Black Band Disease (BBD) in the coral *Acropora hyacinthus*
using nanopore metagenomic sequencing data.

The analysis was completed as part of
[Workshop 4](https://mb5370.bioinformatics.guide/workshop4.html)
of the MB5370 Marine Genomics module.

Precomputed assembly, binning and CheckM results supplied
with the workshop were used to continue the analysis.
A total of 14 genome bins were selected for taxonomic
classification using GTDB-Tk, gene annotation using Prokka
and metabolic pathway reconstruction using MinPath.

## Key Findings

- A total of 14 genome bins with estimated completeness
  greater than 15% were selected for further analysis.
- Two bins, `contig_328` and `metabat.26`, showed estimated
  completeness above 97% and low contamination.
- The bin `metabat.26` was classified as
  *Roseofilum reptotaenium_A* and contained all four gene
  families associated with photosynthesis light reactions.
- Two bins contained gene families associated with
  tetrathionate reduction, although the evidence for
  a complete pathway was weak.

These findings helped me understand how metagenomic
analysis can be used to investigate microbial diversity
and potential metabolic functions associated with coral
disease.

## Analysis

1. [Assembly](01_assembly.md)
2. [Binning](02_binning.md)
3. [Bin quality](03_bin_quality.md)
4. [Taxonomy](04_taxonomy.md)
5. [Gene annotation](05_gene_annotation.md)
6. [Metabolic pathways](06_metabolic_pathways.md)

## Repository layout

Each step has a numbered R Markdown file at the top of
the repository and a folder where its commands are run.

| Step | Notes | Folder | Tool |
| --- | --- | --- | --- |
| Assembly | `01_assembly.Rmd` | `flye/` | Flye |
| Binning | `02_binning.Rmd` | `metabat/` | MetaBAT 2 |
| Bin quality | `03_bin_quality.Rmd` | `checkm/` | CheckM |
| Taxonomy | `04_taxonomy.Rmd` | `gtdbtk/` | GTDB-Tk |
| Gene annotation | `05_gene_annotation.Rmd` | `prokka/` | Prokka |
| Metabolic pathways | `06_metabolic_pathways.Rmd` | `minpath/` | MinPath |

## Combined Report

`index.Rmd` joins all six steps into one web page.
Knitting this file generates `index.html`, which contains
the complete analysis and scientific interpretation.

## Data and Reproducibility

The sequencing data and precomputed results were supplied
through the Marine Genomics teaching environment.

The R Markdown files document the commands used throughout
the workshop. Large sequencing files, assemblies and genome
bins are excluded from this repository using `.gitignore`.