### Reads quality control 

1. How is the quality of your data?  

The raw data are of good quality except for a few bases(15 on the strands) and were trimmed at the pre-processing step. The low quality tails were removed using Trimmomatic tools.

2. How important is read preprocessing for downstream analyses and why?  

Preprocessing is a very crucial step because removing low-quality bases and adapters improves assembly accuracy and mapping rates, reducing errors in downstream analysis. To have a final assembly of good quality and inferences preprocessing and cleaning need to be done thorughly. 

3. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses? 

For the project the FastQC report produced a very good quality report. "Fails” in FastQC reports are usually caused by issues like low base quality, adapter contamination, overrepresented sequences, or GC content bias. These problems can lead to poor read alignment or inaccurate variant calling in downstream analyses. Addressing them with preprocessing helps ensure cleaner, more reliable data.

### Reads preprocessing 

4. How many reads have been discarded after trimming? 

Only 15 bases form both forward and reverse reads were removed. 

5. How can this affect your future analyses and results? 

This will certainly improve my assembly as the bases are of ambiguous on the leading and trailing ends. Discarding data may reduce the data volume but since this is very small it won't affect the analysis much.

6. How is the quality of your data after trimming? 

Trimmed data of very good quality. 

7. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why? 

I used following parameters, for adapter removal and crop the nosy bases at head on both reads. 

ILLUMINACLIP:$TRIMMOMATIC_ADAPTERS/TruSeq3-PE.fa:2:30:10 \
LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 HEADCROP:15 MINLEN:36

### Genome and Metagenome Assembly 

8. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer? 

k-mers are subsequences of length k. Small k leads to more overlaps but can cause repeats and misassemblies; large k reduces errors but needs higher coverage and may fragment assembly. 

9. Some assemblers can include a read-correction step before doing the assembly. What is this step doing? 

It corrects sequencing errors in reads by identifying and fixing mismatches or indels before assembly to improve contig accuracy.


### Annotation 

10. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ? 


11. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem? Binning evaluation 


12. What is the difference between the estimates of “contamination” and “heterogeneity”? 


13. Is it useful to have a rough ID of your assembled genome? Why? 

### Homology search 

14. What is the e-value and the bitscore? How do they relate to your database’s size? Do we expect low or high values of e-values and bitscores for the best blast matches? 

### Mapping 

15. What can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects? 


16. Why can there be reads that don’t align to genes? How does that relate to the type of sequencing data you are mapping? 


### Expression analyses 

17. What effect and implications does the p-value selection have on the expression results? 

Stricter p-values reduce false positives but may miss true positives.

18. What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant? 
 
q-value adjusts p-value for multiple testing (FDR). Use q-values to determine significance.

19. What would you do to increase the statistical power of your expression analysis?

I would use more reads and use proper normalization techniques and also if I can reduce the variablity in data specially for samples like heat-treatment 2 I would do.