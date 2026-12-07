BBD Metagenome: Metabolic Pathways
================
Christo Potteparambil Nijo
2026-12-07

<!--
Explain what this step does and why, and copy each command you ran into a
bash chunk. R chunks run from the top of the repository.
-->

Metabolic pathways inferred from the Prokka annotations with MinPath.
Commands for this step were run in `minpath/`.

## Introduction

After gene annotation, the next step was to investigate the potential
metabolic functions of the microorganisms associated with Black Band
Disease (BBD).

MinPath was used to infer metabolic pathways from the Enzyme Commission
(EC) numbers obtained through Prokka annotation.

The analysis focused particularly on pathways associated with
photosynthesis and sulfur metabolism, as these processes are relevant to
the microbial community found in Black Band Disease.

## Exploring Prokka Annotation Results

The annotation table for `metabat.5` was initially examined to identify
the columns containing locus tags and EC numbers.

``` bash
head ../prokka/metabat.5/metabat.5.tsv
```

## Extracting Enzyme Commission Numbers

The locus tags and EC numbers were extracted from columns 1 and 5 of the
annotation table using awk.

``` bash
head ../prokka/metabat.5/metabat.5.tsv | awk -F '\t' '{print $1,$5}'
```

Entries without an assigned EC number were then excluded.

``` bash
head ../prokka/metabat.5/metabat.5.tsv | awk -F '\t' '$5{print $1,$5}'
```

The output was formatted as a tab-separated table, and the column header
was removed.

``` bash
head ../prokka/metabat.5/metabat.5.tsv | awk -F '\t' '$5{OFS="\t";print $1,$5}' | grep -v '^locus'
```

The same filtering process was applied to the complete annotation table,
and the extracted EC numbers were saved in a separate file for MinPath
analysis.

``` bash
cat ../prokka/metabat.5/metabat.5.tsv | awk -F '\t' '$5{OFS="\t";print $1,$5}' | grep -v '^locus' > metabat.5.ec
```

## Metabolic Pathway Reconstruction Using MinPath

### Batch Extraction of EC Numbers

After extracting the EC numbers for metabat.5, the same process was
applied to all 14 selected genome bins.

``` bash
while read bin;do
   cat ../prokka/$bin/${bin}.tsv | awk -F '\t' '$5{printf("%s\t%s\n", $1,$5)}' | grep -v '^locus' > ${bin}.ec;
done < ../checkm/bbd_topbins.txt
```

This loop generated a separate EC annotation file for each selected
genome bin. These files were then used as input for metabolic pathway
reconstruction with MinPath.

MinPath was used to identify a minimal set of metabolic pathways that
could explain the enzyme annotations detected within each genome bin.

The analysis was initially performed using `metabat.5` to examine the
pathway reconstruction process.

``` bash
minpath -ec metabat.5.ec -report metabat.5.ec.report -details metabat.5.ec.details
```

The command generated a pathway summary report and a detailed file
containing information about the predicted metabolic pathways.

### Examination of MinPath Results

``` bash
head metabat.5.ec.report
```

The MinPath report contains pathway identifiers, naive predictions,
MinPath predictions, the total number of associated gene families and
the number of families detected.

A naive prediction indicates that at least one associated gene family
was detected. MinPath uses a more conservative approach to reduce
unnecessary pathway predictions.

However, a pathway retained by MinPath does not necessarily contain
every gene family required for its function.

### Batch Metabolic Pathway Reconstruction

After examining the results for metabat.5, MinPath was applied to all 14
genome bins selected using the CheckM completeness threshold.

``` bash
while read bin;do
   minpath -ec ${bin}.ec -report ${bin}.ec.report -details ${bin}.ec.details;
done < ../checkm/bbd_topbins.txt
```

This loop processed the EC annotation file for each selected genome bin
and generated the corresponding pathway report and details files.

### Verification of Output Files

The generated files and EC annotation entries were examined using the
following commands.

``` bash
ls -lh
```

``` bash
wc -l *.ec
```

``` bash
ls *.ec.report | wc -l
```

``` bash
ls *.ec.details | wc -l
```

### Summary of Generated Outputs

| Output                | Number |
|-----------------------|-------:|
| Selected genome bins  |     14 |
| EC number files       |     14 |
| EC annotation entries |  4,848 |
| MinPath report files  |     14 |
| MinPath details files |     14 |

Initially, pathway reports were missing for `metabat.62` and
`metabat.10`. MinPath was therefore run separately for these two genome
bins.

``` bash
minpath -ec metabat.62.ec -report metabat.62.ec.report -details metabat.62.ec.details

minpath -ec metabat.10.ec -report metabat.10.ec.report -details metabat.10.ec.details
```

The final checks confirmed that pathway reports and details files were
available for all 14 selected genome bins.

## Question 4.1 – Photosynthesis Light Reactions

### Pathway Identification

The photosynthesis light reactions pathway (PWY-101) was examined across
the 14 selected genome bins.

``` bash
grep 'PWY-101' *.ec.report
```

### Results

| Genome bin | Naive | MinPath | Gene families found | Total gene families | Coverage |
|------------|------:|--------:|--------------------:|--------------------:|---------:|
| contig_328 |     1 |       0 |                   1 |                   4 |      25% |
| metabat.26 |     1 |       1 |                   4 |                   4 |     100% |
| metabat.28 |     1 |       0 |                   1 |                   4 |      25% |
| metabat.3  |     1 |       1 |                   1 |                   4 |      25% |

### How many bins contain at least one gene family from this pathway?

Four genome bins contained at least one gene family associated with the
photosynthesis light reactions pathway: `contig_328`, `metabat.26`,
`metabat.28` and `metabat.3`.

### Which bin contains all the required gene families?

The bin `metabat.26` contained all four gene families listed for
PWY-101, giving 100% gene family coverage.

### For which bins does MinPath retain the pathway?

MinPath retained the pathway for `metabat.26` and `metabat.3`.

However, metabat.3 contained only one of the four associated gene
families. Therefore, the evidence for this pathway was considerably
stronger in metabat.26.

### Taxonomic Classification

The taxonomic identities of the four genome bins were examined using the
GTDB-Tk classification results.

``` bash
grep -w 'metabat.26' ../gtdbtk/out/gtdbtk.bac120.summary.tsv

grep -w 'metabat.3' ../gtdbtk/out/gtdbtk.bac120.summary.tsv

grep -w 'metabat.28' ../gtdbtk/out/gtdbtk.bac120.summary.tsv

grep -w 'contig_328' ../gtdbtk/out/gtdbtk.bac120.summary.tsv
```

| Genome bin | Phylum           | Taxonomic identification  |
|------------|------------------|---------------------------|
| contig_328 | Bacteroidota     | UBA2561 sp002340355       |
| metabat.26 | Cyanobacteria    | Roseofilum reptotaenium_A |
| metabat.28 | Desulfobacterota | Desulforegulaceae         |
| metabat.3  | Firmicutes_A     | Vallitaleaceae            |

### Scientific Interpretation

The most interesting result was obtained from metabat.26, which
contained all four gene families associated with photosynthesis light
reactions.

GTDB-Tk classified this bin as *Roseofilum reptotaenium_A*, a member of
the phylum Cyanobacteria. CheckM also estimated its completeness at
97.56%, with contamination of only 0.67%.

The high genome completeness, cyanobacterial classification and full
gene family coverage provide strong genomic evidence for its potential
photosynthetic capabilities.

This finding is relevant to Black Band Disease because cyanobacteria are
important photosynthetic members of the microbial mat.

The other three bins contained only one of the four associated gene
families. Although MinPath retained the pathway for metabat.3, its low
gene family coverage provides limited evidence for a functional
photosynthesis pathway.

GTDB-Tk also reported a questionable domain assignment for metabat.3,
meaning that its classification should be interpreted with caution.

Overall, metabat.26 provided the strongest evidence for photosynthetic
potential among the selected bins.

## Question 4.2 – Superpathway of Tetrathionate Reduction

### Pathway Identification

The superpathway of tetrathionate reduction (PWY-5360) was investigated
to explore the potential involvement of the selected microorganisms in
sulfur metabolism.

``` bash
grep 'PWY-5360' *.ec.report
```

### Results

| Genome bin | Naive | MinPath | Gene families found | Total gene families | Coverage |
|------------|------:|--------:|--------------------:|--------------------:|---------:|
| metabat.40 |     1 |       0 |                   1 |                   3 |    33.3% |
| metabat.62 |     1 |       0 |                   1 |                   3 |    33.3% |

### How many bins contain the pathway PWY-5360?

Two genome bins, `metabat.40` and `metabat.62`, contained at least one
gene family associated with the superpathway of tetrathionate reduction.

However, neither pathway was retained by MinPath. Therefore, the
presence of the complete pathway could not be established in either bin.

### Taxonomic Classification

The taxonomic classifications of the two genome bins were examined using
the GTDB-Tk results.

``` bash
grep -w 'metabat.40' ../gtdbtk/out/gtdbtk.bac120.summary.tsv

grep -w 'metabat.62' ../gtdbtk/out/gtdbtk.bac120.summary.tsv
```

| Genome bin | Phylum | Order | Family | Genus |
|----|----|----|----|----|
| metabat.40 | Campylobacterota | Campylobacterales | Arcobacteraceae | Halarcobacter |
| metabat.62 | Campylobacterota | Campylobacterales | Sulfurospirillaceae | Sulfurospirillum_A |

### What order do these bins belong to? Are they in the same family?

Both genome bins belong to the order Campylobacterales within the phylum
Campylobacterota.

However, they belong to different families. Metabat.40 belongs to
Arcobacteraceae, while metabat.62 belongs to Sulfurospirillaceae.

### How strong is the evidence that these bins really have this pathway?

The evidence is weak because both genome bins contained only one of the
three gene families associated with PWY-5360, representing approximately
33.3% coverage.

Although both bins had a naive prediction value of 1, their MinPath
values were 0. This indicates that the pathway was not retained during
metabolic pathway reconstruction.

The results therefore provide some evidence of pathway-associated genes
but insufficient evidence for the presence of a complete tetrathionate
reduction pathway in either genome bin.

### Scientific Interpretation

Sulfur metabolism is important when studying Black Band Disease because
hydrogen sulfide accumulation within the microbial mat may contribute to
coral tissue damage.

Although metabat.40 and metabat.62 contained gene families associated
with tetrathionate reduction, the low gene family coverage and absence
of a MinPath prediction make it difficult to determine their
contribution to sulfur metabolism.

Incomplete genome recovery may also explain why some pathway-associated
genes were not detected.

In addition, GTDB-Tk reported a questionable domain assignment for
metabat.62, which introduces further uncertainty into its taxonomic
interpretation.

The available results do not establish whether either microorganism
contributes to hydrogen sulfide production within the BBD microbial
community.

## Limitations

The metabolic pathways identified in this analysis were inferred from
predicted gene annotations rather than direct measurements of metabolic
activity.

Several genome bins had relatively low completeness, meaning that some
genes may not have been recovered during assembly and binning.

Gene families may also be shared between different metabolic pathways.
Therefore, detecting an individual gene family does not necessarily
establish the presence of a particular functional pathway.

These limitations need to be considered when interpreting the MinPath
predictions.

## Conclusion

The metabolic pathway analysis provided insight into the potential
functions of microorganisms associated with Black Band Disease.

Among the 14 selected genome bins, metabat.26 showed the strongest
evidence for photosynthesis light reactions. This was supported by its
classification as *Roseofilum reptotaenium_A*, high genome completeness
and the detection of all four pathway-associated gene families.

In contrast, the evidence for tetrathionate reduction in metabat.40 and
metabat.62 was weak because both bins had limited gene family coverage
and neither pathway was retained by MinPath.

This workshop demonstrated how genome quality assessment, taxonomic
classification, gene annotation and metabolic pathway reconstruction can
be combined to investigate the potential ecological functions of
microorganisms within a complex marine microbial community.
