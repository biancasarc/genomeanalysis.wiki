# Project Plan – Genome Analysis
## AIM OF PROJECT
The aim of the project is to perform a de novo chromosome assembly from a combination of Illumina short reads and Nanopore long reads combined with Hi-C scaffolding technology. This will allow us to identify genes, both general and species-specific, that account for the heat tolerance phenotypes in N. japonicum. 

### The main goals are:
1.	Genome assembly
2.	Genome polishing
3.	Assembly quality assessment - Busco and Quast.
4.	Transcriptome assembly
5.	Structural and functional annotation.
6.	Differential expression analysis (including different comparisons)

## SOFTWARES AND CHECKPOINTS


| Analysis Type                          | Software          | Description                                                                 | Time         | Checkpoint |
|------------------------------------|----------------|---------------------------------------------------------------------------|-------------|------------|
| **Genome assembly**                | Canu           | De novo whole-genome shotgun assembler. For long-read sequences.         | 17h         | 07-Apr     |
|                                    | Flye           | De novo assembler for long reads - Nanopore                               | 5h          | 08-Apr     |
| **Genome polishing**               | Pilon          | Identifies inconsistencies in the input genome by comparing short reads against long reads. | 12h         | 10-Apr     |
|                                    | RepeatMasking  | Detects and maps repeat sequences, which could interfere with the analysis. | 1h 40mins   | 11-Apr     |
| **RNA assembly**                   | Trinity        | De novo reconstruction of transcriptome from RNA.                        | 5.5h        | 25-Apr     |
| **Assembly quality assessment**    | BUSCO          | Can evaluate the quality of both genome and transcriptome, by analysing the conserved genes. | -           | 25-Apr     |
|                                    | QUAST          | Evaluates the quality of a new genome.                                   | <15 min     | 25-Apr        |
| **Structural and functional annotation** | BRAKER2        | Structural annotation pipeline. Uses genomic and RNA data to generate gene structure annotations. | 3h 20mins   | 02-May     |
|                                    | eggNOGmapper   | Functional annotation. Compares with already known ontology entries.     | 2h          | 02-May     |
| **Differential expression analysis** | BWA           | Mapping tool. Best suited for DNA reads, therefore will be used for genome mapping. | 1h          | 09-May     |
|                                    | hisat2         | Mapping tool. Maps RNA reads to reference.                              | 20min       | 09-May     |
|                                    | STAR           | Fast RNA-seq mapper. Detects splice-junctions between exons.            | 15min       | 09-May     |
|                                    | featureCounts  | Tool to quantify gene expression levels. Uses the annotation file to assign reads to genomic features. | 12h         | 09-May     |
|                                    | Orthofinder   | This is used to identify shared and unique genes across moss species.   | 15min-1h    | 14-May     |

### Data organization:

* genomeanalysis
    * analyses
        * dna_assembly
        * dna_polishing
        * rna_assembly
        * annotation
        * expression
    * code
        * dna_assembly
        * dna_polishing
        * rna_assembly
        * annotation
        * expression
    * data