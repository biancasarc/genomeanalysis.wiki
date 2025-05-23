## Preprocessing
The analysis was started by preprocessing the reads:

* __FastQC__ is a quality control tool that analyzes raw sequencing data to provide visual reports on metrics like base quality, GC content, and sequence duplication. [👾check out my code😎](https://github.com/biancasarc/genomeanalysis/blob/main/code/preprocessing/fastqc.txt)
* __Trimmomatic__ is a preprocessing tool that trims and filters sequencing reads by removing adapters, low-quality bases, and other unwanted sequences to improve data quality before analysis. [👾check out my code😎](https://github.com/biancasarc/genomeanalysis/blob/main/code/preprocessing/trimmomatic.txt)

### FastQC

#### Illumina forward seq - R1
#### FastQC per base sequence quality
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/preprocessing/illumina%20r1%20per%20base%20q.png)

The plot shows the distribution of base quality scores across all positions in the reads. The results show very good quality - the average Phred quality scores are high (>30). The line showing the quality is in the green area, except for the base pairs after position 135. However, this can be expected to happen at the end of the sequences, where the confidence of the reads is lower.

#### GC content
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/preprocessing/illuminar1%20gc%20content.png)

This graph shows the GC content distribution across the sequence, compared to a theretical normal distribution that is expected. We can see that the GC content looks close to what we would expect, with no major biases or evidence of contamination.

#### Illumina reverse seq - R2

The results are almost identical to the forward seq. With these results, we are safe to proceed to assemply.
#### FastQC per base sequence quality
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/preprocessing/illumina%20r2%20per%20base%20q.png)

#### GC content
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/preprocessing/illumina%20r2%20per%20base%20gc.png)

### Trimmomatic

Result:
```
Input Read Pairs: 20979851 Both Surviving: 20250146 (96.52%) Forward Only Surviving: 399035 (1.90%) Reverse Only Surviving: 258525 (1.23%) Dropped: 72145 (0.34%)
```
Trimmomatic dropped 0.34% of the reads due to lower quality. This is a very small percentage, but is expected since the raw data was clean and had little ambiguity, as proved earlier by FastQC.


## Genome assembly
De novo assembly was performed using __Flye__ on clean Nanopore reads. Flye is a genome assembler that constructs long DNA sequences by overlapping noisy long reads, typically from technologies like Oxford Nanopore or PacBio. It builds a repeat graph from the reads, resolves repeats, and generates a consensus assembly to reconstruct the genome.

[👾check out my code😎](https://github.com/biancasarc/genomeanalysis/blob/main/code/dna_assembly/flye_assembly.txt)

The resulting assembly was analysed with QUAST. Here are the results:

#### GC content
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/dna_assembly/gc%20content.png)

The GC content is 42%, which is moderate. There is no significant skewness in the graph which would indicate contamination or bias.

#### Cumulative plot

![](https://github.com/biancasarc/genomeanalysis/blob/main/images/dna_assembly/cummulative%20plot.png)

The cumulative plot line rises steeply in the beginning and then stabilizes, indicating that a few rage contigs cover most of the genome. This is exactly what we're expecting to hear, since we're sequencing one whole chromosome, and theoretically all sequences should be able to fit together.

#### NX plot

![](https://github.com/biancasarc/genomeanalysis/blob/main/images/dna_assembly/nx%20plot.png)

From this plot we can extract the N50, which seems to be just over 2Mbp. High N50 values like these indicate high continuity, which is what we're aiming for. 

Here is the QUAST report:
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/dna_assembly/text%20results.png)

Some notable elements are that the total length of the alignment is almost 17 Mbp, and the longest contig is 4.6 Mbp, which is a good result. There are also no unidentified nucelotides (0 N's), which means we don't have ambiguity.

## Genome polishing

Genome polishing is performed with __Pilon__ with the purpose of improving the assembly by correcting small errors (SNPs, indels, and misassemblies) with the help of aligned short-read data. In this case, Illumina short reads were used for polishing. It works by comparing the obtained alignment with the short reads, enhancing accuracy for downstream analysis.

[👾check out my code😎](https://github.com/biancasarc/genomeanalysis/blob/main/code/polishing/pilon_script.sh)

Here are the results:

#### GC content


![](https://github.com/biancasarc/genomeanalysis/blob/main/images/polishing/gc%20content%23.png)

#### Cumulative plot


![](https://github.com/biancasarc/genomeanalysis/blob/main/images/polishing/cummulative.png)

#### NX PLOT


![](https://github.com/biancasarc/genomeanalysis/blob/main/images/polishing/nx%20plot.png)

All the results above are very similar to the results we obtained before polishing. The cumulative plot plateaued slightly higher than before the polishing, which means there was a minimal imporvement. The GC content is still between 40 and 60%, having a nearly identical distribution to the one before polishing. The NX plot also doesn't show major changes.


Here is the QUAST report:


![](https://github.com/biancasarc/genomeanalysis/blob/main/images/polishing/text%20report.png)

The statistics are very similar to the ones before Pilon. The largest contig has also not changed in size.

## Scaffolding

Scaffolding is a step in genome assembly where contigs are ordered, oriented, and linked together into longer sequences called scaffolds. This is done using information about how sequences are physically or spatially related, it this case using Hi-C data. This step is done quite early on in order to have a scaffolded, great quality genome to use in downstream analysis.

Scaffolding is done with __YAHS__, which is a tool that uses Hi-C data. It builds chromosome-scale scaffolds by assuming that regions of the genome that are physically close will have high interaction frequencies.
[👾check out my code😎](https://github.com/biancasarc/genomeanalysis/blob/main/code/scaffolding/yahs.sh)

Visualisation is done with the help of __Juicer__, a pipeline for processing Hi-C data. It aligns Hi-C reads to a reference (or an assembly), detects ligation junctions, and generates Hi-C contact maps. These maps can be used by tools like 3D-DNA or YAHS to perform scaffolding. Juicer outputs .hic files, which are useful for visualizing the interaction matrix in tools like Juicebox.
[👾check out my code😎](https://github.com/biancasarc/genomeanalysis/blob/main/code/scaffolding/juicer_preprocess.sh)

Here are the results obtained with the help of QUAST:

#### Cumulative plot
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/scaffolding/cummulative%20plot.png)

The cumulative plot is visibly steeper that before, which means we have much better contiguity. The scaffolding step successfully merged the contigs, and created a more continuous assembly.

#### GC content
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/scaffolding/gc%20content.png)

The GC content remained the same which is expected since we didn't make any changes to the nucleotides.

#### NX plot
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/scaffolding/nx%20plot.png)

The NX plot shows true improvements. Both N50 and N75 are now close to 16 Mbp, which is almost the length of the whole genome. A single contig almost makes up the whole alignment - this means that at this step __we successfuly assembled chromosome 3 of *Niphotrichum japonicum*__.

The QUAST report gives an even better insight into what's happening:
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/scaffolding/text%20report.png)

Indeed, the largest contig is almost 16 Mbp, while the whole genome is almost 17Mbp. The other contigs, which are very small, are probably due to the lower quality end of the sequence where there is some ambiguity, as signaled by __FastQC__ at the very beginning of the analysis.

#### Juicer contact map
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/scaffolding/juicer%20plot.png)

The Juicer contact map is a heatmap that shows how frequently different parts of the genome interact with each other. Here, axes X and Y are genomic coordinates, and each pixel represents an interaction frequency between two regions. The bright red indicates high interactions between the regions. In this case, we see a long, bright and almost always continuous red line. This indicates a contiguous and correctly ordered scaffold. There are a few intrerruptions to the red line, that suggest areas with lesser interaction. We can even hypothesize that that one of those points could be the centromere of the chromosome, since they are non-coding regions, so there would be no interaction.
In the lower right region we can see some black lines, which indicate where the other small condigs begin.

An important observation is that **scaffolding was the most significat step in increasing the quality and contiguity of the alignment**, far surpassing polishing. 

## Read coverage calculation

The read coverage was calculated with BEDTools. [👾check out my code😎](https://github.com/biancasarc/genomeanalysis/blob/main/code/read_coverage/read_coverage_bedtools.txt)

These statistics show how many times the genome is covered by the reads. These are the results:
```
control_1.sorted.bam Average coverage =  100.396
control_2.sorted.bam Average coverage =  86.2084
control_3.sorted.bam Average coverage =  93.5796
heat_treated_1.sorted.bam Average coverage =  93.8417
heat_treated_2.sorted.bam Average coverage =  89.7358
heat_treated_3.sorted.bam Average coverage =  87.4984
````

Read coverages around show that the RNA mapping to the alignment went very well and are a marker that the downstream analyses will be reliable. The difference coverages between the reads are likely due to differences in alignment, RNA degradation or sequencing depth, not really indicating a biological meaning.

---


Results for annotation and differential expression to be found in **"Differential Expression Results"** page.


---

## Chloroplast assembly

The chloroplast assembly was performed with GetOrganelle, and later checked with Quast. [👾check out my code😎](https://github.com/biancasarc/genomeanalysis/blob/main/code/get_organelle/get_organelle.sh)


#### Cumulative plot
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/chloroplast_assembly/cummulative_plot.png)

#### GC comtent
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/chloroplast_assembly/GC%20content.png)

#### Nx plot
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/chloroplast_assembly/nx_plot.png)

#### Quast report
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/chloroplast_assembly/quast_report.png)


The total length of the chloroplast alignment is 1719 bases, which is very short - a plant's chloroplast genome is around ∼140 kb (Elsevier, 2025). An N50 of 582 indicates that there is a lot of fragmentation, and little contiguity. In such a small alignment, 12 contigs is quite a high number. However they are all similar in size, according to Nx plot. The GC content is low, but that is expected since many chloroplast genomes have a GC proportion of around 30% (Liu et al., 2025). Even if the log GC count is a good sign, it is certain that we only obtained a small portion of the chloroplast genome. This could be because chromosome 3 only has a portion of the chloroplast genes, and therefore we don't have all the sequences to build a whole alignment.


### References

Elsevier. (n.d.). Chloroplast genome. ScienceDirect. Retrieved May 23, 2025, from https://www.sciencedirect.com/topics/biochemistry-genetics-and-molecular-biology/chloroplast-genome

Liu, PH., Yuan, Q., Liu, H. et al. Comprehensive analysis of complete chloroplast genome sequence of Morina L.. Sci Rep 15, 14858 (2025). https://doi.org/10.1038/s41598-025-99504-9