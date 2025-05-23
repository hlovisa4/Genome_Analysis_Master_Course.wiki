This is the wiki for Lovisa Hambäck's project in the course Genome Analysis spring 2025. The aim of the project was to examine which gene in the moss Niphotrichum japonicum are responsible for its heat stress tolerence, following the article by Zhou et al. (2023): https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2023.1271357/full

Step 1. Preprocessing \
I started with checking the quality of my illumina reads using FASTQC before and after trimming using trimmomatic. The quality was good before with no positions with quality score below 20, as shown with the high retention rate of the trimming (98.8%). After the trimming, the FASTQC was still excellent, which is reasonable considering not much changed during the trimming (trimmed_{1P/2P}_fastqc.html) https://raw.githubusercontent.com/hlovisa4/Genome_Analysis_Master_Course/refs/heads/main/trimmed_1P_fastqc.html

https://raw.githubusercontent.com/hlovisa4/Genome_Analysis_Master_Course/refs/heads/main/trimmed_2P_fastqc.html

Step 2. Genome assembly \
The Nanopore long-read DNA data was assembled using two different assemblers, Canu and Flye. Quast analysis was performed to determine which assembly to move forward with and the Flye assembly was selected due to lower amounts of contigs (48 vs 107), higher N50 (2069003 vs 864513) and lower L50 (3 vs 6). These results are shown in the directories quast_analysis and quast_analysis_canu in this github. 
https://github.com/hlovisa4/Genome_Analysis_Master_Course/blob/main/quast_analysis/report.txt

https://github.com/hlovisa4/Genome_Analysis_Master_Course/blob/main/quast_analysis_canu/report.txt

The assembly was also evaluated using BUSCO, which showed a 9.9% completeness, which is due to the fact that there is only one chromosome assembled.

  -------------------------------------------------------------------------------------------
    |Results from dataset viridiplantae_odb10                                                  |
    -------------------------------------------------------------------------------------------
    |C:9.9%[S:8.7%,D:1.2%],F:0.2%,M:89.9%,n:425,E:7.1%                                         |
    |42    Complete BUSCOs (C)    (of which 3 contain internal stop codons)                    |
    |37    Complete and single-copy BUSCOs (S)                                                 |
    |5    Complete and duplicated BUSCOs (D)                                                   |
    |1    Fragmented BUSCOs (F)                                                                |
    |382    Missing BUSCOs (M)                                                                 |
    |425    Total BUSCO groups searched                                                        |
    -------------------------------------------------------------------------------------------

For an extra analysis, I also ran Merqury to assess the assembly which showed that the error rate was 0.0186% and the qv was 37.3, which is really good as well. \
The assembly was a bit fragmented with 48 contigs, but considering the good Merqury results we can assume that the main contigs are still in good quality. \
To polish the flye assembly, the Illumina was first aligned to the Nanopore assembly using BWA, and the polishing was performed using Pilon. Lastly, the repeats in the pilon fasta-file were masked using RepeatMasker. 

Step 3. Annotation \
Structural annotation was performed using BRAKER2 by comparing the reference genome against all RNA samples and 2465 genes were identified. The braker.gtf file was translated to protein sequences in a .aa-file and this file was the input for the functional annotation by EggNog-mapper. Roughly 10% of all structural genes did not annotate as functional genes by EggNog, maybe due to the fact that they are not present in the eggnog database or there were some errors in mapping them to the reference gene. 

Step 4. Expression Analysis \
Each RNA sample was first aligned to the reference through hisat2, which produced a .bam file for each sample, that was then sorted and indexed. Of the original RNA, only 9% mapped to the assembly which is due to the fact that the DNA is only one chromosome while the RNA comes from the whole genome. These alignments were used for the differential expression  genome using featureCounts to extract the expression levels into a counts.txt file with the counts for each gene and sample. This data was  analysed using an R-script for DESeq ("DeSeq.R" in this github) and when sorting the genes by their padj-value to get the most differently expressed genes, the results showed that the most differently expressed genes were the following:

| Gene ID              | baseMean  | log2FoldChange | lfcSE     | stat     | pvalue        |
|----------------------|-----------|----------------|-----------|----------|---------------|
| file_1_file_1_g1493  | 679.732   | 3.92292        | 0.406360  | 9.65380  | 4.73668e-22   |
| file_1_file_1_g176   | 594.543   | 3.74189        | 0.419137  | 8.92760  | 4.35369e-19   |
| file_1_file_1_g663   | 997.400   | -3.75297       | 0.420490  | -8.92524 | 4.44734e-19   |
| file_1_file_1_g1492  | 964.393   | 3.51897        | 0.414142  | 8.49702  | 1.94525e-17   |
| file_1_file_1_g1905  | 36326.326 | 4.27996        | 0.523662  | 8.17314  | 3.00457e-16   |
| file_1_file_1_g51    | 165.462   | 3.88669        | 0.474563  | 8.19004  | 2.61141e-16   |

They show extremely low p-values indicating that the expression difference is statistically significant, and the log2Fold change show that these genes are expressed 2^4 times more in the heat stressed mosses (except for gene g663 which is expressed 2^-4 times (less than control)). Looking at the histogram for the frequency of different p-values, there is a lot of genes that are expressed differently in the heat stressed samples (low p-value). \
![](https://github.com/hlovisa4/Genome_Analysis_Master_Course/blob/main/Histogram_expression.png)

Unfortunatly, these were all genes that were not annotated by eggnog-mapper and I was unable to find the function, which could be further examined using homology search. 
