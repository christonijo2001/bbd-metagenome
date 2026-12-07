BBD Metagenome: Binning
================
Christo Potteparambil Nijo
2026-12-07

<!--
Explain what this step does and why, and copy each command you ran into a
bash chunk. R chunks run from the top of the repository.
-->

Binning of the assembled contigs into genomes with MetaBAT 2. The
binning results were stored in `metabat/` and inspected from the main
project directory.

## Metagenomic Binning

After assembly, the contigs need to be grouped to identify potential
genomes belonging to different microorganisms. This process is known as
metagenomic binning.

MetaBAT 2 groups contigs based on similarities in their sequence
composition and sequencing coverage. This helps separate genetic
material from different microorganisms within a mixed microbial
community.

For this workshop, the precomputed binning results supplied with the
teaching dataset were used.

## Examination of Binning Results

The available genome bin files were examined from the main project
directory using the following command.

``` bash
ls metabat/bins_bbd/
```

## Results

A total of 75 genome bin files were identified, consisting of 74
numbered MetaBAT bins and an additional file named `contig_328.fa`.

These files were used as input for the next stage of the metagenomic
analysis.

## Scientific Interpretation

Binning helps separate assembled DNA sequences into groups that may
represent individual microbial genomes. This is particularly useful when
studying Black Band Disease (BBD), as the disease is associated with a
diverse microbial community.

However, not every bin represents a complete genome. Some bins may
contain only a small portion of a genome, while others may include
sequences from different organisms.

Therefore, the quality of each bin needs to be assessed before it can be
used for further analysis. In the next stage, CheckM results were used
to examine genome completeness and contamination and select bins for
taxonomic classification and functional analysis.
