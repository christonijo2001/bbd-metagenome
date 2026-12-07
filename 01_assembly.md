BBD Metagenome: Assembly
================
Christo Potteparambil Nijo
2026-12-07

<!--
Explain what this step does and why, and copy each command you ran into a
bash chunk. R chunks run from the top of the repository.
-->

Assembly of the BBD nanopore reads with Flye. Commands for this step
were run in `flye/`.

## Linking the Sequencing Data

A symbolic link was created to access the original BBD nanopore
sequencing reads without copying the large sequencing file into the
working directory.

``` bash
ln -s /pvol/data/metagenome_assembly/bbd_0.1.fastq.gz .
```

## Metagenome Assembly Using Flye

Flye was selected to assemble the nanopore reads into longer DNA
sequences known as contigs. Metagenome mode was used because the Black
Band Disease (BBD) sample contains genetic material from a community of
different microorganisms rather than a single organism.

The following shell script was saved as `run_flye_bbd.sh`.

``` bash
#!/bin/bash
#SBATCH --time=720
#SBATCH --cpus-per-task=12 --mem=20gb

echo "Starting flye bbd in $(pwd) at $(date)"

flye --nano-hq bbd_0.1.fastq.gz --threads 12 --out-dir bbd --meta

echo "Finished flye bbd in $(pwd) at $(date)"
```

## Job Submission

The assembly job was submitted to the SLURM scheduler using 12 CPUs and
20 GB of memory, with a maximum runtime of 12 hours.

``` bash
sbatch run_flye_bbd.sh
```

## Monitoring the Assembly

The status and resource usage of the assembly job were checked using its
assigned job ID (778).

``` bash
sacct -j 778 --format=JobID,State,MaxRSS,Elapsed
```

The assembly output was checked to determine whether the final FASTA
file had been generated.

``` bash
ls -l bbd/assembly.fasta
```

The assembly was still running and had not generated the final FASTA
file when checked. The job was subsequently cancelled.

``` bash
scancel 778
```

``` bash
sacct -j 778 --format=JobID,State,MaxRSS,Elapsed
```

## Using the Supplied Assembly

As the assembly job was cancelled before completion, the precomputed
assembly supplied for the workshop was used to continue with the
remaining stages of the analysis.

The assembly file was checked from the main project directory.

``` bash
cd ~/bbd-metagenome
ls -lh flye/bbd/assembly.fasta
```

The supplied assembly file was approximately 66 MB in size and was
available for subsequent genome binning.

## Scientific Significance

Genome assembly is an important first step in metagenomic analysis
because it combines sequencing reads into longer contigs. These contigs
can then be grouped into genome bins to investigate the different
microorganisms present in the BBD microbial community.

Although the Flye assembly was not completed independently during this
workshop, submitting and monitoring the job provided practical
experience in running bioinformatics software through a SLURM scheduler.
The supplied assembly allowed the subsequent stages of the metagenomic
analysis to continue.
