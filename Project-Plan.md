# Project Plan – Genome Analysis
## AIM OF PROJECT
The aim of the project is to perform a de novo chromosome assembly from a combination of Illumina short reads and Nanopore long reads combined with Hi-C scaffolding technology. Further, we will perform differential expression analysis using 3 control RNA-seq, and 3 heat treated RNA-seq. This will allow us to identify genes, both general and species-specific, that account for the heat tolerance phenotypes in N. japonicum. 

### The main steps and tools are:
1.	Reads pre-processing
> * FastQC
> * Trimmomatic
2.	Genome assembly
> * FLYE
3.	Assembly quality assessment
> * BUSCO
> * QUAST
4.	DNA mapping
> * BWA
5.	Genome polishing
> * Pilon
6. Polish quality assessment
> * QUAST
7. Polished DNA mapping
> * BWA
8. Duplicate marking
> * Samtools
9.	Hi-C Scaffolding *(extra analysis)*
> * YAHS
> * Juicer
10. Scaffold quality assessment
> * QUAST
11. Repeat Masking
> * RepeatMasker
12. RNA mapping
> * hisat2
13. Structural annotation
> * BRAKER2
14. Functional annotation
> * eggNOGmapper
15. Differential expression analysis
> * featureCounts
> * DESeq2
16. Chloroplast assembly and annotation *(extra analysis)*



## SOFTWARES AND CHECKPOINTS
| Analysis                          | Software       | Description                                                                                                                                  | Time        | Checkpoint | Done or Nah |
|----------------------------------|----------------|----------------------------------------------------------------------------------------------------------------------------------------------|-------------|------------|--------------|
| Reads pre-processing             | FastQC         | Checks quality of short reads.                                                                                                               | 10min       | 07-Apr     | ✅          |
|                                  | Trimmomatic    | Trims Illumina (FASTQ) to remove adapters.                                                                                                   | 20min       | 07-Apr     | ✅          |
| Genome assembly                  | Flye           | De novo assembler for long reads - Nanopore                                                                                                  | 5h          | 07-Apr     | ✅          |
| Assembly quality assessment      | BUSCO          | Can evaluate the quality of both genome and transcriptome, by analysing the conserved genes.                                                 |             | 08-Apr     |              |
|                                  | QUAST          | Evaluates the quality of a new genome.                                                                                                       | <15 min     |            |✅            |
| DNA mapping: Assembly + Illumina   | BWA            | Takes short Illumina reads and aligns them to the assembled genome to figure out what goes where. The output is a BAM file.                                                                                                    | 1h          | 10-Apr     |✅            |
| Genome polishing                 | Pilon          | Identifies inconsistencies in the input genome by comparing short reads against long reads.                                                  | 12h         | 10-Apr     |✅             |
| Polish quality assessment        | QUAST          | Evaluates the quality of polished genome.                                                                                                       | <15 min     | 11-Apr     |✅            || RepeatMasking                    | RepeatMasker   | Detects and maps repeat sequences, which could interfere with the analysis.                                                                  | 1h 40mins   | 11-Apr     |              |
| DNA mapping: Polished Assembly + Hi-C | BWA          | Takes Hi-C reads and aligns them to the assembled genome to figure out what goes where. The output is a BAM file.                                                                                          | 1h     | 25-Apr     |✅            |
| Duplicate marking                | Samtools          | Marking the duplicates so that they're not used for analysis.                                                                                       |       | 25-Apr     |  ✅             |
| Hi-C Scaffolding                 | Yahs           | Scaffolds genome using Hi-C data. Works with Nanopore.                                                                                       | 1h          | 25-Apr     | ✅              |
| Scaffolding quality assessment        | QUAST          | Evaluates the quality of the scaffolded genome.                                                                                                       | <15 min     | 28-Apr     |✅            || Repeat Masking                   | RepeatMasker   | Screens DNA sequences and detects repeats and low complexity regions.                                                                                                   |  1h   | 27-Apr     |              |✅ |
| RepeatMasking                    | RepeatMasker   | Detects and maps repeat sequences, which could interfere with the analysis.                                                                  | 1h 40mins   | 11-Apr     |   ✅ |
| RNA Mapping                      | hisat2         | Mapping tool. Maps RNA reads to reference.                                                                                                   | 20min       | 27-Apr     |  ✅            |
| Structural and functional annotation | BRAKER2     | Structural annotation pipeline. Uses genomic and RNA data to generate gene structure annotations                                            | 3h 20mins   | 27-Apr     |      ✅         |
|                                  | eggNOGmapper   | Functional annotation. Compares with already known ontology entries.                                                                         | 2h          | 28-Apr     |   ✅            |
| Differential expression analysis | featureCounts  | Tool to quantify gene expression levels. Uses the annotation file to assign reads to genomic features.                                      | 12h         | 09-May     |     ✅          |
|                                  | Orthofinder    | This is used to identify shared and unique genes across moss species.                                                                       | 15min–1h    | 09-May     |              |
| Assembly of chloroplast genome   | GetOrganelle   | Tool specialised in organelle genome assembly.                                                                                               | 2h          | 14-May     |              |
| Annotation of chloroplast genome| eggNOGmapper   | Functional annotation. Compares with already known ontology entries.                                                                         | 2h          | 14-May     |              |
| PROJECT                          | PRESENTATION   | !!!                                                                                                                                          |             | 28-May     |              |


### Data organization:
Path:


    /home/bianc/genomeanalysis

* genomeanalysis

    * code
        * preprocessing
        * dna_assembly
        * dna_mapping
        * polishing

    * data
        * raw_data
             #this file has soft links to the raw data in paper 4
        * illumina_bam ???

    * results
        * preprocessing
             * fastqc
             * trimmomatic
        * dna_assembly
        * dna_assembly_quality
             * busco
             * quast
        * dna_mapping
        * polishing
             * polishing_quality

There is also a remote directory used for files that are too big. The path is:

    /proj/uppmax2025-3-3/nobackup/work/bianca/

Here, the following directories are found:

* bianca
    * dna_mapping


*Find metadata file in the main branch.*