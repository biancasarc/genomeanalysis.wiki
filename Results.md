## Preprocessing
The analysis was started by preprocessing the reads:

* __FastQC__ is a quality control tool that analyzes raw sequencing data to provide visual reports on metrics like base quality, GC content, and sequence duplication. [👾 check code](https://github.com/biancasarc/genomeanalysis/blob/main/code/preprocessing/fastqc.txt)
* __Trimmomatic__ is a preprocessing tool that trims and filters sequencing reads by removing adapters, low-quality bases, and other unwanted sequences to improve data quality before analysis. [👾 check code](https://github.com/biancasarc/genomeanalysis/blob/main/code/preprocessing/trimmomatic.txt)

![](https://github.com/biancasarc/genomeanalysis/blob/main/images/preprocessing/illumina%20r1%20per%20base%20q.png)

## Genome assembly
De novo assembly was performed using __Flye__ on clean Nanopore reads. Flye is a genome assembler that constructs long DNA sequences by overlapping noisy long reads, typically from technologies like Oxford Nanopore or PacBio. It builds a repeat graph from the reads, resolves repeats, and generates a consensus assembly to reconstruct the genome.

[👾 check code](https://github.com/biancasarc/genomeanalysis/blob/main/code/dna_assembly/flye_assembly.txt)

![](https://github.com/biancasarc/genomeanalysis/blob/main/data/01_dna_assembly_results/quast/basic_stats/GC_content_plot.png)
