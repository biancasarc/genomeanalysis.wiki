
## Preprocessing
The analysis was started by preprocessing the reads:

* __FastQC__ is a quality control tool that analyzes raw sequencing data to provide visual reports on metrics like base quality, GC content, and sequence duplication. [👾check out my code😎](https://github.com/biancasarc/genomeanalysis/blob/main/code/preprocessing/fastqc.txt)
* __Trimmomatic__ is a preprocessing tool that trims and filters sequencing reads by removing adapters, low-quality bases, and other unwanted sequences to improve data quality before analysis. [👾check out my code😎](https://github.com/biancasarc/genomeanalysis/blob/main/code/preprocessing/trimmomatic.txt)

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


## Genome assembly
De novo assembly was performed using __Flye__ on clean Nanopore reads. Flye is a genome assembler that constructs long DNA sequences by overlapping noisy long reads, typically from technologies like Oxford Nanopore or PacBio. It builds a repeat graph from the reads, resolves repeats, and generates a consensus assembly to reconstruct the genome.

[👾check out my code😎](https://github.com/biancasarc/genomeanalysis/blob/main/code/dna_assembly/flye_assembly.txt)

The resulting assembly was analysed with QUAST. Here are the results:

#### GC content
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/dna%20assembly/gc%20content.png)

The GC content is 42%, which is moderate. There is no significant skewness in the graph which would indicate contamination or bias.

#### Cummulative plot
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/dna%20assembly/cummulative%20plot.png)

The cummulative plot line rises steeply in the beginning and then stabilizes, indicating that a few rage contigs cover most of the genome. This is exactly what we're expecting to hear, since we're sequencing one whole chromosome, and theoretically all sequences should be able to fit together.

#### NX plot
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/dna%20assembly/nx%20plot.png)

From this plot we can extract the N50, which seems to be just over 2Mbp. High N50 values like these indicate high continuity, which is what we're aiming for. 

Here is the QUAST report:
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/dna%20assembly/text%20results.png)

Some notable elements are that the total length of the alignment is almost 17 Mbp, and the longest contig is 4.6 Mbp, which is a good result. There are also no unidentified nucelotides (0 N's), which means we don't have ambiguity.

## Genome polishing

Genome polishing is performed with Pilon with the purpose of improving the assembly by correcting small errors (SNPs, indels, and misassemblies) with the help of aligned short-read data. In this case, Illumina short reads were used for polishing. It works by comparing the obtained alignment with the short reads, enhancing accuracy for downstream analysis.

[👾check out my code😎](https://github.com/biancasarc/genomeanalysis/blob/main/code/polishing/pilon_script.sh)

Here are the results:

#### GC content
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/polishingh/gc%20content%23.png)

#### Cummulative plot
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/polishingh/cummulative.png)

#### NX PLOT
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/polishingh/nx%20plot.png)

All the results above are very similar to the results we obtained before polishing. The cummulative plot plateaued slightly higher than before the polishing, which means there was a minimal imporvement. The GC content is still between 40 and 60%, having a nearly identical distribution to the one before polishing. The NX plot also doesn't show major changes.


Here is the QUAST report:
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/polishingh/text%20report.png)

The statistics are very similar to the ones before Pilon. The largest contig has also not changed in size.

## Scaffolding

caffolding is a step in genome assembly where contigs are ordered, oriented, and linked together into longer sequences called scaffolds. This is done using information about how sequences are physically or spatially related, it this case using Hi-C data. This step is done quite early on in order to have a scaffolded, great quality genome to use in downstream analysis.

Scaffolding is done with YAHS, which is a tool that uses Hi-C data. It builds chromosome-scale scaffolds by assuming that regions of the genome that are physically close will have high interaction frequencies.
[👾check out my code😎](https://github.com/biancasarc/genomeanalysis/blob/main/code/scaffolding/yahs.sh)

Visualisation is done with the help of Juicer, a pipeline for processing Hi-C data. It aligns Hi-C reads to a reference (or an assembly), detects ligation junctions, and generates Hi-C contact maps. These maps can be used by tools like 3D-DNA or YAHS to perform scaffolding. Juicer outputs .hic files, which are useful for visualizing the interaction matrix in tools like Juicebox.
[👾check out my code😎](https://github.com/biancasarc/genomeanalysis/blob/main/code/scaffolding/juicer_preprocess.sh)


![](https://github.com/biancasarc/genomeanalysis/blob/main/images/scaffoldin/gc%20content.png)

![](https://github.com/biancasarc/genomeanalysis/blob/main/images/scaffoldin/gc%20content.png)

![](https://github.com/biancasarc/genomeanalysis/blob/main/images/scaffoldin/nx%20plot.png)

![](https://github.com/biancasarc/genomeanalysis/blob/main/images/scaffoldin/text%20report.png)

![](https://github.com/biancasarc/genomeanalysis/blob/main/images/scaffoldin/juicer%20plot.png)