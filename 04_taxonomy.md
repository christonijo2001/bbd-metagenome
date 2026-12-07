BBD Metagenome: Taxonomy
================
Christo Potteparambil Nijo
2026-12-07

<!--
Explain what this step does and why, and copy each command you ran into a
bash chunk. R chunks run from the top of the repository.
-->

Taxonomic classification of the selected genome bins with GTDB-Tk.
Commands for this step were run in `gtdbtk/`.

## Preparing the Selected Genomes

Following the assessment of genome quality, the 14 bins selected using
the CheckM completeness threshold were prepared for taxonomic
classification.

The selected bin identifiers and their corresponding file paths were
examined before copying the genome files into the `genomes` directory.

``` bash
cd ~/bbd-metagenome/gtdbtk

while read bin;do echo $bin;done < ../checkm/bbd_topbins.txt

while read bin;do echo "../metabat/bins_bbd/${bin}.fa";done < ../checkm/bbd_topbins.txt

while read bin;do cp "../metabat/bins_bbd/${bin}.fa" genomes;done < ../checkm/bbd_topbins.txt
```

## Taxonomic Classification Using GTDB-Tk

GTDB-Tk was used to classify the selected genome bins against the Genome
Taxonomy Database (GTDB). This provides information about the
microorganisms represented in the Black Band Disease (BBD) metagenome.

The following shell script was saved as `run_gtdbtk.sh`.

``` bash
#!/bin/bash
#SBATCH --time=120
#SBATCH --cpus-per-task=2 --mem=56gb

echo "Starting gtdbtk in $(pwd) at $(date)"

shopt -s expand_aliases
alias gtdbtk='apptainer run -B /pvol:/pvol,/pvol/data/mg/gtdbtkdata/release207_v2/:/refdata /pvol/data/sif/gtdbtk.sif'

gtdbtk classify_wf -x fa --cpus 2 --genome_dir genomes --out_dir out --skip_ani_screen

echo "Finished gtdbtk in $(pwd) at $(date)"
```

## Job Submission

The classification job was submitted to the SLURM scheduler using two
CPUs and 56 GB of memory, with a maximum runtime of two hours.

``` bash
sbatch run_gtdbtk.sh
```

The job was assigned ID 779 and completed successfully in 36 minutes and
45 seconds.

## Examination of Taxonomic Results

Following completion of the GTDB-Tk job, the bacterial taxonomy summary
was examined.

The first two columns were extracted to display the genome bin
identifiers and their taxonomic classifications.

``` bash
cut -f1,2 out/gtdbtk.bac120.summary.tsv
```

The number of lines in the summary file was also checked.

``` bash
wc -l out/gtdbtk.bac120.summary.tsv
```

The summary contained 15 lines, including the header, confirming that
results were available for all 14 selected genome bins.

The taxonomy summary was copied into the main `gtdbtk` directory so that
it could be included in the GitHub repository without uploading the
complete analysis output directory.

``` bash
cp out/gtdbtk.bac120.summary.tsv .
```

## Taxonomic Classification Results

| Genome bin | Phylum             | Genus              | Species                   |
|------------|--------------------|--------------------|---------------------------|
| contig_328 | Bacteroidota       | UBA2561            | UBA2561 sp002340355       |
| metabat.10 | Unclassified       | Unassigned         | Unassigned                |
| metabat.16 | Campylobacterota   | Poseidonibacter    | Unassigned                |
| metabat.26 | Cyanobacteria      | Roseofilum         | Roseofilum reptotaenium_A |
| metabat.28 | Desulfobacterota   | Unassigned         | Unassigned                |
| metabat.29 | Desulfobacterota   | Unassigned         | Unassigned                |
| metabat.3  | Firmicutes_A       | Unassigned         | Unassigned                |
| metabat.35 | Bacteroidota       | Winogradskyella    | Unassigned                |
| metabat.38 | Campylobacterota   | Halarcobacter      | Unassigned                |
| metabat.40 | Campylobacterota   | Halarcobacter      | Unassigned                |
| metabat.47 | Firmicutes_A       | Unassigned         | Unassigned                |
| metabat.5  | Bacteroidota       | DT-34              | Unassigned                |
| metabat.51 | Desulfobacterota_I | Maridesulfovibrio  | Unassigned                |
| metabat.62 | Campylobacterota   | Sulfurospirillum_A | Unassigned                |

Of the 14 selected genome bins, 13 were classified to phylum level or
below. Two bins received species-level classifications, while metabat.10
remained unclassified at the phylum level.

## Scientific Interpretation

The classification results showed that the BBD metagenome contained a
diverse range of bacterial groups, including Cyanobacteria,
Bacteroidota, Campylobacterota, Desulfobacterota, Desulfobacterota_I and
Firmicutes_A.

One particularly interesting result was metabat.26, which was classified
as *Roseofilum reptotaenium_A*. Members of the genus Roseofilum are
associated with Black Band Disease in corals and are relevant to
understanding photosynthesis within the microbial mat.

The bin contig_328 was classified as UBA2561 sp002340355, belonging to
the phylum Bacteroidota. This was also one of the two most complete
genomes identified from the CheckM results.

Several bacterial groups potentially associated with sulfur metabolism
were identified, including members of Desulfobacterota and
Campylobacterota.

These classifications provide a useful starting point for investigating
the metabolic roles of different microorganisms within the BBD
community. However, taxonomy alone cannot establish which metabolic
pathways are present or active.

## Limitations

Most genome bins could not be classified to species level. This may be
related to incomplete genome recovery or limited similarity to available
reference genomes.

GTDB-Tk also reported questionable domain assignments for some bins,
meaning that these classifications should be interpreted with caution.

The selected bins represent only part of the microbial community, as
bins with completeness of 15% or less were excluded from further
analysis.

Gene annotation using Prokka and metabolic pathway reconstruction using
MinPath were therefore required to investigate the potential functions
of the
