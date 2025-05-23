# Heat Stress-Related Genes

### DESeq2: MA plot

![](https://github.com/biancasarc/genomeanalysis/blob/main/images/differential_expression/all_genes_differential_expr.png)

This plot shows differential expression results: x axis is the average expression level of each gene, and y axis is the log2fold change between the two conditions. Gray dots are genes without a significant differential expression, and blue dots are statistically significant. This graph shows the spread of significant genes. Most genes that are significant are clustered close to the y=0 axis, meaning that most significant genes don't have such "extreme" overexpression and underexpression levels.

---


The 10 most significat genes by log2FoldChange, escore and padj are:

| eggNOG_OGs | Description                                                             | Preferred_name | avg_control_expr | avg_heat_expr | regulation | log2FoldChange | escore       | padj       |
|------------|-------------------------------------------------------------------------|----------------|------------------|----------------|------------|----------------|--------------|------------|
| 28NEG      | stay-green                                                              | SGR1           | 10.93593104      | 205.9049865    | up         | 4.245547603    | 4.245547603  | 1.71E-09   |
| 2E6DZ      | -                                                                       | -              | 1201.24257       | 61.40820163    | down       | -4.287352653   | 4.287352653  | 1.57E-11   |
| COG1131    | ABC transporter A family member                                         | -              | 561.3761458      | 5.87493771     | down       | -6.51635294    | 6.51635294   | 1.81E-11   |
| COG0666    | response to abiotic stimulus                                            | -              | 733.1616455      | 23.27304054    | down       | -4.963864078   | 4.963864078  | 2.92E-09   |
| COG0464    | cell division. post-translational modification, protein turnover, and chaperones | -              | 3.662175327      | 87.25358013    | up         | 4.554082709    | 4.554082709  | 3.05E-08   |
| 2CNS9      | -                                                                       | -              | 1.626322388      | 67.30923294    | up         | 5.40493035     | 5.40493035   | 5.25E-08   |
| 28KH1      | WRKY Transcription Factor                                               | WRKY           | 359.5094352      | 3.52113593     | down       | -6.585879822   | 6.585879822  | 3.71E-11   |
| 29TJ0      | Remorin-like                                                            | -              | 262.6912703      | 13.51241901    | down       | -4.248255124   | 4.248255124  | 3.84E-11   |
| COG0443    | Belongs to the heat shock protein 70 family                             | -              | 1961.82521       | 39584.65366    | up         | 4.334674855    | 4.334674855  | 1.18E-13   |
| 28MUW      | Methyltransferase FkbM domain                                           | -              | 2.473093713      | 102.8850227    | up         | 5.370978166    | 5.370978166  | 1.63E-09   |



[link to table here](https://github.com/biancasarc/genomeanalysis/blob/main/data/09_differential_expression/Final_10_annotated_and_statistics.csv)
---

### 5 Most Overexpressed and 5 Most Underexpressed: a Heatmap 
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/differential_expression/Top_10_differential_expression.png)

In this heatmap, each row represents a gene. The hierarchical clustering on the left groups the genes if they have similar expression patterns. This shows a comparison between the expression levels in each sample. In this representation, genes are in the same order as the table above (from top to bottom).

### Most upregulated and downregulated genes:
![](https://github.com/biancasarc/genomeanalysis/blob/main/images/differential_expression/Plot_top_10_genes.png)


---
Next, we will go in depth into biological interpretation and hypotheses.

### SGR1 - Senescence-Inducible Chloroplast STAYGREEN Protein

- **Gene ID:** SGR1  
- **EggNOG ID:** 28NEG  
- **Expression:** 🔴 Upregulated

This gene contributes to accelerating chlorophyll degradation during plant senescence (Park et al., 2013). During heat stress, chlorophyll is degraded into free Chl and several other phototoxic intermediates (Sakuraba et al., 2014). STAYGREEN (SGR) genes help degrade these intermediates, acting as a detoxification mechanism to limit damage. Heat-induced leaf senescence is an important part of the plant’s stress response, since leaf health closely correlates with lifespan and resistance (Zhang et al., 2021). Upregulation of SGR genes during chlorophyll degradation has been observed in many plant species such as pea (*Pisum sativum*), tomato (*Solanum lycopersicum*), and tall fescue (*Festuca arundinacea*) (Sakuraba et al., 2014).

---

### ATP-Binding Cassette (ABC) Transporter

- **Gene ID:** -  
- **EggNOG ID:** COG1131  
- **Expression:** 🔵 Downregulated

ABC transporters form a large gene superfamily involved in responses to environmental stress (El-Gebali et al., 2024). Under heat stress, plants face secondary effects such as dehydration. In wheat, ABC transporters have been significantly downregulated during heat, and they are known to transport hydrophobic protective compounds across membranes to mitigate drought stress (Wang et al., 2024).

---

### Gene Encoding An07g05970 Protein – Response to Abiotic Stimulus

- **Gene ID:** 4981864  
- **EggNOG ID:** COG0666  
- **Expression:** 🔵 Downregulated

This gene is involved in cell adhesion and protein targeting, and has been associated with lipid transport and metabolism (Huerta-Cepas et al., 2019). While not directly connected to heat stress, it may be downregulated to conserve ATP for more urgent cellular responses.

---

### CBX – Heterochromatin Proteins

- **Gene ID:** EGK70327.1  
- **EggNOG ID:** COG0464  
- **Expression:** 🔴 Upregulated

CBX proteins, part of the HP1 family, are involved in chromatin organization (UniProt, 2024). Though no direct link with heat stress has been found, epigenetic regulation is common under environmental stress, including heat (Huang et al., 2024). These proteins may stabilize chromatin or regulate the expression of heat-response genes.

---

### WRKY Transcription Factor

- **Gene ID:** WRKY  
- **EggNOG ID:** 28KH1  
- **Expression:** 🔵 Downregulated

WRKY transcription factors are key regulators in stress response, including senescence and abiotic stress (Phukan et al., 2016). In *Arabidopsis thaliana*, WRKY48 negatively impacts heat acclimation, and its downregulation could be part of a protective response (Zhang et al., 2021b).

---

### Remorin-Coding Gene

- **Gene ID:** -  
- **EggNOG ID:** 29TJ0  
- **Expression:** 🔵 Downregulated

Remorin proteins, associated with the plasma membrane, play diverse roles in plant responses (Jarsch & Ott, 2011). Upregulation has been linked to cold tolerance in *Deschampsia antarctica*, while downregulation under heat is expected (Wang et al., 2022).

---

### HSP70 – Heat Shock Protein

- **Gene ID:** 885946  
- **EggNOG ID:** COG0443  
- **Expression:** 🔴 Upregulated

HSP70 proteins are molecular chaperones that prevent protein aggregation and aid in refolding during stress (Wang et al., 2016). In *Physcomitrella patens*, HSP70 was linked to dehydration recovery, highlighting its role in broader stress resistance.

---

### Methyltransferase FkbM

- **Gene ID:** -  
- **EggNOG ID:** 28MUW  
- **Expression:** 🔴 Upregulated

Although the FkbM family has not been directly associated with heat stress, other methyltransferases such as SDG25 play roles in maintaining the expression of stress-response genes during and after heat exposure (Liu et al., 2020). This gene might influence gene expression in recovery phases.

---

Two genes are missing their descriptions: 2E6DZ and 2CNS9, identified here by their eggNOG_OGs. There genes had no functional information or known ortholog - therefore I am hypothesizing that they are species specific mechanisms involved in heat stress devense. More research and analysis needs to be done to understand the function and origins of these genes.

---

## Final thoughts and what I would do differently:

In this part of the study, i focused on the 10 genes that had the most "extreme" upregulation and downregulation, measuring by the Log2Fold values. However, judging from the MA plot, most of the genes that are significant don't actually present such big differences in expression between the control and heat treated samples, as they are pooled close to the y=0 axis. Instead of looking for the biggest differences in expressions, I would try to find the biggest groups of gene families, or genes that are annotated with the same GO term so that they participate in the same biological process and their expression is linked. The magnitude of expression is not always the most significant factor - just because a gene is expressed at a lower level doesn’t mean it can't have an even more impactful phenotypic effect than a highly expressed genes. If I were to redo the project, I would focus on finding significant GO terms, and overall more trends in protein families, such as heat shock protein families (HSPs)

---

# References

- El-Gebali, S., et al. (2024). Comprehensive analysis of ABC transporters in wheat under abiotic stress. *BMC Genomics*, 25, 63. https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-024-10063-1  
- Huerta-Cepas, J., et al. (2019). eggNOG 5.0: A hierarchical, functionally and phylogenetically annotated orthology resource. *Nucleic Acids Research*, 47(D1), D309–D314. https://eggnog5.embl.de  
- Huang, Y., et al. (2024). Epigenetic regulation in response to abiotic stress in plants. *Agronomy*, 14(9), 2105. https://www.mdpi.com/2073-4395/14/9/2105  
- Jarsch, I. K., & Ott, T. (2011). Perspectives on remorin proteins, membrane rafts, and their role during plant–microbe interactions. *Molecular Plant-Microbe Interactions*, 24(1), 7–12. https://www.mdpi.com/1424-2818/14/9/711  
- Liu, X., et al. (2020). SDG25 plays a role in regulating gene expression under heat stress in Arabidopsis. *Plant Cell Reports*, 39, 1711–1721. https://pubmed.ncbi.nlm.nih.gov/33278042/  
- Park, S.-Y., et al. (2013). The senescence-induced staygreen protein regulates chlorophyll degradation. *New Phytologist*, 198(2), 345–355. https://nph.onlinelibrary.wiley.com/doi/10.1111/nph.12175  
- Phukan, U. J., et al. (2016). WRKY transcription factors: molecular regulation and stress responses in plants. *Frontiers in Plant Science*, 7, 760. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4091213/  
- Sakuraba, Y., et al. (2014). Stay-green and chlorophyll catabolic enzymes interact at the onset of leaf senescence in rice. *FEBS Letters*, 588(5), 1006–1012. https://febs.onlinelibrary.wiley.com/doi/10.1016/j.febslet.2014.09.018  
- UniProt (2024). CBX1 - Chromobox protein homolog 1. *UniProt Knowledgebase*. https://www.uniprot.org/uniprotkb/P83916  
- Wang, Y., et al. (2016). Heat shock protein 70 is involved in dehydration tolerance. *Scientific Reports*, 6, 33650. https://www.nature.com/articles/srep33650  
- Wang, Y., et al. (2022). Remorin protein expression and cold stress responses in wheat. *Diversity*, 14(9), 711. https://www.mdpi.com/1424-2818/14/9/711  
- Wang, Z., et al. (2024). Functional analysis of ABC transporters in wheat during heat stress. *Plant Physiology and Biochemistry*, 205, 105–115. https://pmc.ncbi.nlm.nih.gov/articles/PMC11855456/  
- Zhang, H., et al. (2021). The leaf senescence regulation network in response to heat stress in Arabidopsis. *Frontiers in Plant Science*, 12, 802731. https://pmc.ncbi.nlm.nih.gov/articles/PMC8027311  
- Zhang, Y., et al. (2021b). WRKY48 negatively regulates heat stress acclimation in Arabidopsis. *Plant Journal*, 108(1), 25–38. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8541500/
