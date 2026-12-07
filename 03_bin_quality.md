BBD Metagenome: Bin Quality
================
Christo Potteparambil Nijo
2026-12-07

<!--
Explain what this step does and why, and copy each command you ran into a
bash chunk. R chunks run from the top of the repository.
-->

Completeness and contamination of each bin, estimated with CheckM, and
selection of the most complete bins for further analysis. Commands for
this step were run in `checkm/`.

## Bin Quality Assessment

Following metagenomic binning, the quality of the recovered genome bins
needs to be assessed before further analysis.

CheckM estimates genome completeness and contamination using marker
genes. Completeness provides an estimate of how much of the expected
genome has been recovered, while contamination indicates the possible
presence of sequences from other organisms.

For this workshop, the precomputed CheckM results supplied with the
teaching dataset were used.

The first few results were examined using the following command.

``` bash
head checkm_results_bbd.txt
```

## Selection of Genome Bins

Genome bins with estimated completeness greater than 15% were selected
for further taxonomic and functional analysis, following the workshop’s
selection threshold.

``` bash
cat checkm_results_bbd.txt | awk '$13>15{print $1}' > bbd_topbins.txt
```

The awk command filters the results using the completeness values in
column 13 and saves the corresponding bin identifiers to a text file
named `bbd_topbins.txt`.

The selected genome bins were examined using:

``` bash
cat bbd_topbins.txt
```

The number of selected bins was determined using:

``` bash
wc -l bbd_topbins.txt
```

## Results

A total of 14 genome bins with estimated completeness greater than 15%
were selected for further analysis.

The quality estimates for seven of the selected bins are presented
below.

| Bin ID     | Completeness (%) | Contamination (%) |
|------------|-----------------:|------------------:|
| contig_328 |            97.62 |              1.64 |
| metabat.26 |            97.56 |              0.67 |
| metabat.5  |            54.72 |              1.60 |
| metabat.35 |            30.47 |              0.52 |
| metabat.38 |            29.31 |              0.00 |
| metabat.47 |            28.95 |              1.75 |
| metabat.29 |            28.82 |              0.00 |

The two most complete bins were `contig_328` and `metabat.26`, both with
estimated completeness above 97% and relatively low contamination.

In comparison, the other bins presented in the table had considerably
lower completeness.

## Scientific Interpretation

The high completeness and low contamination estimates of contig_328 and
metabat.26 make them particularly useful for investigating the genetic
and metabolic characteristics of the Black Band Disease microbial
community.

Although several other bins were less complete, they may still contain
useful information about the microorganisms present within the
community.

However, incomplete genome recovery can affect the results of functional
analysis. For example, the absence of a gene from an incomplete genome
bin does not necessarily mean that the organism lacks that gene.

This limitation is important when interpreting metabolic pathways
associated with photosynthesis and sulfur metabolism.

The 14 selected genome bins were retained for subsequent taxonomic
classification using GTDB-Tk and gene annotation using Prokka.
