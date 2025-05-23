To get a 4: \
Reads quality control \
1. What is the structure of a FASTQ file? How is the quality of the data stored in
the FASTQ files and how are paired reads identified? \
Four lines: Header, sequence, + separation line and quality score in form of ascii characters. The quality is measured as Phred score which is the confidence of that nucleotide. \
Paired reads are identified as having the same headers in the same order and the second files contain reverse reads. \
2. What is read preprocessing? \
Quality control and adapter trimming. Also removing contaminating sequences. \
3. What parameters are of interest when looking into read quality? \
Phred score (if the quality drops at the end of the reads), GC content (detect unexpected variations), per base nucleotide content (to detect sequencing bias), distribution of quality scores across the reads, amount of “N”s in the sequence.  \


Genome and Metagenome Assembly \
4. What does it mean to assemble genomic reads and what should the output
be? \
Assembly means to put together reads that are overlapping into a whole genomic sequence. \
5. What information can you get from the plots and reports given by the assembler (if you get any)? \
I can check for errors in the .log-file and from the .txt-file I can check N50, amount of contigs, estimated genome size. I can visualize the graph file which can show me the information from the other files, but with easier visual identification of eg repeats (flye_graph.png in the github). \
6. What intermediate steps generate informative output about the assembly? \
Intermediate outputs like the graph above and k-mer histograms can tell us about the assembly process and what has happened (for example we can see bove that the genome was fragmented. \
7. How many contigs do you expect? How many do you obtain? \
Ideally I would expect 1 contig for the whole chromosome. However, I got 48 contigs meaning that my assembly is a bit fragmented. Still, three of these make up for over 50% and there are a lot of very small contigs. \
8. What are “contigs”, “unitigs” and “scaffolds”? \
Contigs are DNA segments that overlap to create a continuous sequence. Unitigs are overlapping segments that do not conflict each other. Scaffolds are a series of contigs.  \
9. Do you expect the same result between different assemblers, for the same data? \
No, as they use slightly different algorithms. For example, the canu assembly produced many more contigs. \
10. What does it mean that coverage of a genome is 98% at depth of 40X? \
That means that 98% of the bases in the genome have been sequenced 40 times. \
11. Would you expect to see other letters than A, T, G, C in the DNA sequence of an assembly? If so, what would they mean? \
N: means “any nucleotide”. \

Assembly evaluation \
12. What are the measures that we can use to summarize the quality of an
assembly? Name and explain at least three. \
N50 - the length of the shortest contig of the ones that make up 50% of the genome - a large number here means that we have an assembly thats primarily made up of larger contigs, which is good. \
L50 - the number of contigs that make up 50% of the genome. A small number here means that we have an assembly that's made up of large contigs - good. \
BUSCO - we can evaluate how many of the conserved single-copy orthologs (which are expected to be found in all organisms in a certain group) that are present in the assembly.  \
13. How does your assembly compare with the reference assembly? What could have caused the differences? \
According to the paper, chromosome 3 is roughly 16.4 Mbp and I have 17 MBp. The difference can be due to the fact that my assembly is fragmented, and that the ends of the fragments may be redundant. \
14. Do you think your assembly is better/worse than the public one? \
It will be worse, since they had data from the whole genome. \

Annotation \
18. What is the difference between structural and functional annotation?
Structural annotation focuses on identifying exons and introns while functional annotations focus on identifying what the genes do. \
19. What types of features are detected by the software? Would you trust the prediction of some features over others and why? \
The structural annotation detects exons, introns, start and stop codons, transcripts and genes. Since this is built from transcriptome data I would trust the prediction of exons more than introns, as introns could be predicted just from missing expression at the data acquisition moment.  \
20. Why is it more difficult to do the functional annotation in eukaryotic genomes? \
Because they have introns and also alternative splicing, so one structural gene can become several functioning proteins. \
21. How can you evaluate the quality of the obtained functional annotation? \
You can analyse how many of the annotated structural genes that are present after the functional annotation, cross-reference against another genome or transcriptome, and look at the e-values of the predictions (should be low). \

Homology search \
22. What available variants of Blast+ are out there and what type of
query/database do they use? \
There are multiple Blast+ variants. Blastn uses a nucleotide database to compare different nucleotide sequences, blastp uses a protein database to compare protein queries, blastx also uses a protein database but has nucleotides as its query, while tblastn searches a protein query against a nucleotide database and tblastx translates nucleotide queries to proteins and compares that to a translated nucleotide database. \
23. How relevant is the output format that you choose? \
It is highly relevant and depends on your later data handling and analysis. The standard output format is easy to read but other output formats may be required for downstream analyses. \


Mapping \
25. What are SAM files and what information can we find in them? How are BAM files different from SAM files and why do we always want to have BAM
instead of SAM files? \
SAM files are text files which contain information about biological sequences mapped to a reference genome. BAM files are compressed binary versions of SAM files and require much less storage, which is why we prefer them over SAM files. \
26. What percentage of your reads map back to your contigs? Why do you think that is? \
Around 9%, which is reasonable as we have RNA reads from the whole genome but only DNA from one chromosome. \
27. What do you interpret from your read coverage differences across the
genome? \
Using deeptools bamCoverage, I generated .bw files and plotted them using R to get these plots: \

![](https://github.com/hlovisa4/Genome_Analysis_Master_Course/blob/main/Coverage_plot.pdf)

I can see that there is a lot more coverage in the first half, but higher coverage peaks in the second half. This can mean that there are certain genes in the second half that are more expressed. \
28. Do you see big differences between replicates? \
Most of them follow the same pattern with a peak in the beginning and around 3e+06, but sample1 behaves a bit differently with a less prominent peak in the beginning. Sample 1 and 5 also have a much higher coverage at position 3e+06. \


Read counting \
30. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would
indicate that a gene is expressed? \

78% of all genes have an average gene count > 0 so most genes are expressed. However, you may want to increase that threshold to say that the gene count has to be higher due to statistical reasoning and the fact that there could be alignment errors. \
![](https://github.com/hlovisa4/Genome_Analysis_Master_Course/blob/main/Histogram_read_coverage.png)

Expression analysis \
31. If your expression results differ from those in the published article, why could it be? \
Perhaps this particular chromosome that we are working on has some different proportion of upregulated and downregulated genes. \
32. How do the different samples and replicates cluster together? \
The heat stressed samples clearly group together and two of the controls sample together, while the third one for some reason is more on its own, but still far away from the heat stressed ones. Below is the result from a PCA on the results from DESeq. \

![](https://github.com/hlovisa4/Genome_Analysis_Master_Course/blob/main/PCA_deseq.png)

33. How did you sort your differential expression results? Why? \
I ordered the genes by q-value (padj) to extract the most differently expressed genes, adjusting for false positives. \
34. Do you need a normalization step? What would you normalize against? Does DESeq do it? \
DESeq automatically normalizes my data which is necessary to account for differences in sequencing depth between samples. \


To get a 5: \
Reads quality control \
1. How is the quality of your data? \
The reads are in very high quality - there are no positions that get a quality score below 20, and barely any below 28. \
2. How important is read preprocessing for downstream analyses and why? \
It is very important. Neglecting to preprocess reads, especially bad quality reads, can affect the quality of your results. For example, very bad quality reads may fail to produce a good assembly which of course will be detrimental as everything is based on the assembly. \
3. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses? \
I did not have any fails. These can cause problems such as unmapped reads or affect the assembly which can lead to worse results down the line. \

Reads preprocessing \
4. How many reads have been discarded after trimming?
Only 0.03%, which is very good and shows that my data was of high quality. \
5. How can this affect your future analyses and results? \
It will ensure that future analysis are based on the reads sequenced. We can be more sure that the results of the analyses reflect the collected data then if a lot of the reads would have been discarded. \
6. How is the quality of your data after trimming? \
It is very good, not much changed during the trimming so not much changed in the fastqc-reports. \
7. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why? \
Leading: 3, Trailing: 3, Sliding window: 4:15. These are the common settings and I found no reason to change them, which could have been relevant if I would have had really bad quality data (In that case I would have increased Leading and Trailing to cut off more bases at the end or start). 


Genome and Metagenome Assembly \
8. What are the k-mers? What are the problems and benefits of choosing a
small or a large k-mer? \
k-mers are substrings derived from a DNA sequence which are used to assembly whole genomes. Small k-mers are useful for highly variate or small genomes but have problems with repeated segments. Large k-mers improve assembly of repetitive regions, but are more sensitive to sequencing errors and require higher coverage. \
9. Some assemblers can include a read-correction step before doing the
assembly. What is this step doing? \
Read-correction detects and corrects sequencing errors by correcting low-frequency k-mers. \

Annotation \
10. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ? \
  22114 CDS \
  22114 exon \
   2465 gene \
  18259 intron \
   3092 start_codon \
   3093 stop_codon \
   2898 transcript \
It is good that the amount of start_codon is the same as stop_codon, and that CDS = exon. \
11. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem? \
I had 206 genes that were not annotated by eggnogmapper, which accounts for roughly 10%. This might be due to the fact that these genes are not in the eggnog database, or there is something wrong with them to make them unable to map to the reference gene. \ 

A method to tackle a lot of unnanotated proteins could be to perform traditional homology searches such as BLAST. 

Mapping \
15. What can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects? \
Introns can cause mRNA to not map directly to the DNA, which is a larger problem for eukaryotes than prokaryotes as eukaryotes have more introns. 
16. Why can there be reads that don’t align to genes? How does that relate to the type of sequencing data you are mapping? \
In my case, I am mapping RNA from the whole genome to the DNA assembly of one chromosome. Therefore, RNA related to genes on other chromosomes will not map to this chromosome of course. 

Expression analysis \
17. What effect and implications does the p-value selection have on the expression results? \
That depends on what threshold we want for a differently expressed protein. Higher p-value would include more genes while a lower p-value would restrict the amount of genes. There is a risk to miss potential genes with a low p-value, but to include too many with a high p-value. 
18. What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant? \
q-value is the false discovery rate (FDR)-adjusted p-value, which describes the expected proportion of false positives among the “significant” genes. I would use q-value to showcase the uncertainty in my results. \
19. What would you do to increase the statistical power of your expression analysis? \
I could include more biological samples (the article used more samples from different temperature levels). 
