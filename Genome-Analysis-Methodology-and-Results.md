
## Raw data and symbolic links 
 
Raw data for the projects are very large(Total of 89 GB) hence they were copied as symbolic links from the shared project data folder at UPPMAX.  


<!--!['Figure 01 : Original Data'](https://github.com/nimali-k/genomeAnalysis/blob/main/images/OriginalData.jpg)-->
<img src="https://github.com/nimali-k/genomeAnalysis/blob/main/images/OriginalData.jpg" title="Figure 01 : Original Data" width="400"/>
<img src="https://github.com/nimali-k/genomeAnalysis/blob/main/images/symlinks_data.jpg" title="Figure 01 : Symbolic Data" width="400"/>
<!--!['Figure 02: Symbolic links'](https://github.com/nimali-k/genomeAnalysis/blob/main/images/symlinks_data.jpg)-->

<!--Figure 01: Original Data   &nbsp;&nbsp;&nbsp;&nbsp; <span style="padding-left: 20px;"> Figure 02: Symbolic linked data</span>-->

The reads were generated using Illumina and Oxford-Nanopore sequencing to be used at various stages of the analysis pipeline to fulfil the various requirements of the initial data. Cleaned Nanopore reads were used for the assembly and the assembly was polished with Illumina raw sequence reads(See Polishing section). Illumina Hi-C data were used for scaffolding of the assembled genome.


***
                                                        
## Read quality check with FASTQC and Pre-processing with Trimmomatic.
 
For the initial assembly and analysis cleaned/pre-processed nanopore reads were used and Illumina data were checked with FASTQC to ensure the quality of the data and adapter trimming were performed.  Sequences were checked with FastTQC quality checker (Using [FastQC/0.11.9](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) version on UPPMAX cluster: [FastQC](https://github.com/nimali-k/genomeAnalysis/blob/main/codes/1_quality_check_fastqc.sh)) for their per base sequence quality, adapter content, GC content ..etc. 

<!--!['Figure 03 : Per base Sequence quality for raw data'](https://github.com/nimalik/genomeAnalysis/blob/main/images/seq_quality_forward_untrimmed.jpg)-->
<img src="https://raw.githubusercontent.com/nimali-k/genomeAnalysis/main/images/seq_quality_forward_untrimmed.jpg" title="Figure 03 : Per base Sequence quality for raw data" width="400"/>
<img src="https://github.com/nimali-k/genomeAnalysis/blob/main/images/seq_content.jpg" width="400" title="Figure 04 : Per base sequence content for raw data"/>

Sequences were of good quality except for a few bases(15 on the strands) which were trimmed using Trimmomatic tools( Using Trimmomatic/0.39 version at UPPMAX cluster, [Trimmomatic](https://github.com/nimali-k/genomeAnalysis/blob/main/codes/3_trim_reads.sh)) 15 bases were removed from both the forward and reverse reads and the adapters were removed to obtain good quality reads.  

## De Novo Genome assembly of Nanopore reads

De Novo genome assembly for the pseudochromosome 3 of N. japonicum performed using the Flye/2.9.5 assembler available at UPPMAX cluster[See [Assembly_script](https://github.com/nimali-k/genomeAnalysis/blob/main/codes/2_assembly_flye.sh)]. For the assembly cleaned nanopore reads were used.  Flye is mostly used for noisy long reads(specially Eukaryotic genome assembly) obtained by  Oxford Nanopore Technologies (ONT) or PACBio reads. 
Since the genome has to be polished with Illumina short reads, usage of Flye is considered as a better approach to have a fewer contigs with higher N50 value.   

Summary of the Flye assembler output: 

* Number of contigs: 57
* Total assembly length: 17055406 bp
* Average contig length: 299218 bp
* Longest contig: 3459795 bp
* Shortest contig: 642 bp
* Average coverage: 399.3×
* Circular contigs: 1
* Non-circular contigs: 56

Among the 57 contigs, one is circular, while the remaining 56 are linear. The circular contig may originate from a plasmid or an organellar genome. The total assembly length is approximately 17.1 Mb, and the largest contig spans 3.4 Mb, suggesting a high level of assembly continuity. The average sequencing coverage is nearly 400×, indicating deep sequencing and strong support for the assembly. To further assess the quality, the assembly was evaluated using QUAST, ensuring it is reliable enough for downstream analyses.


## Assembly quality check with QUAST

<img src="https://github.com/nimali-k/genomeAnalysis/blob/main/images/QUAST.jpg" width="600" title="Figure 05 : QUAST report"/>

Report indicates there are no missing nucleotides or unknown nucleotides as the "N" s are zero which can be interpreted as complete sequence compilation with no gaps or unknown bases. Having N50 of 1702682 bp indicates good continuity of the contigs.  The L50 value of 4 and L75 0f 7 indicates only 4 contigs could make the half of the genome length and 7 contigs are could to make 75% of the genome length respectively, which also are indications of good assembly quality.  

## Polish the assembly with Pilon 

After checking the quality of the assembly, sequencing errors were corrected and assembly quality was improved using the Pilon tool and Illumina short-read sequences. Pilon polishing improved the assembly by fixing various SNPs and small indels, specially on contig 10 and contig 101. Some complex regions were fixed with small fixes but lager part of the region remained unresolved.  


## Quality check of the polished assembly using BUSCO

For the polished assembly quality check, BUSCO analysis performed using two plant sets viridiplantae_odb10 and embryophyta_odb10 and the later was considered as the final output. According to it only 9.4% is completed BUSCOs. This is acceptable as only one chromosome is assembled form the whole genome. 

Table 01: BUSCO Summary 

| Metric                              | Value                        |
|-----------------------------------|------------------------------|
| **Complete BUSCOs (C)**            | 9.4% (152 genes)             |
| └─ Single-copy (S)                 | 9.0% (146 genes)             |
| └─ Duplicated (D)                  | 0.4% (6 genes)               |
| **Fragmented BUSCOs (F)**          | 0.4% (7 genes)               |
| **Missing BUSCOs (M)**             | 90.2% (1455 genes)           |
| **Total BUSCO groups searched (n)**| 1614                         |
| **Genes with internal stop codons**| 6                            | 

Table 02:  Assembly Stats Summary

| Metric         | Value         |
|----------------|---------------|
| Contigs        | 57            |
| Total Length   | 17,083,225 bp |
| N50            | 1 Mb          |
| Percent Gaps   | 0%            |

## Repeat Masking the assembly for repeats and inconsistency

A custom library for a _N.japonicum_ species was built using RepeatModeller before using the RepeatMasker to identify repetitive regions specific to the species. Repeat masker then used as a tool to locate and mark the repetitive regions of the polished genome and it will be passed to the annotation with Braker and EggNoG mapper.  

## Structural and functional annotation 

Before the annotation RNA sequence data for the Control were aligned to the repeat masked assembly file using HISAT2 tools. This is an essential step to generate accurate hints for the gene prediction tools and it will improve the structural annotation by identifying the intron-exon boundaries.  

Structural annotation with Braker was a major bottleneck in this analysis because of version and environment setup issues (see [Issues](https://github.com/nimali-k/genomeAnalysis/wiki/Issues-and-Suggestions)). Once the runtime environment was properly configured, Braker performed well. Braker identified a total of 3217 transcripts/mRNA entries, 17717 CDS features and exons in total. Since the braker.gff3 file was not standardized, it was cleaned with AGAT tool to make the cleaned GFF(General Feature Format) file.

The cleaned GFF file was used with EggNOG mapper to annotate the functions of the genome.  

## Differential expression analysis

### Feature Counts

Features were extracted from the cleaned GFF file  using a R script 

Table 03:  Top 10 Upregulated Differently Expressed Genes

| **Gene ID**         | **log2FC** | **padj**        | **Description**                            | **COG Category** |
|---------------------|------------|------------------|---------------------------------------------|------------------|
| NJAPG00000000505    | 2.36       | 2.81e-12         | Vasohibin                                  | S                |
| NJAPG00000014807    | 4.96       | 6.29e-19         | Cell division cycle protein 48             | O                |
| NJAPG00000014813    | 5.70       | 2.55e-16         | Cell division cycle protein 48 homolog     | O                |
| NJAPG00000017433    | 5.26       | 9.14e-18         | –                                           | –                |
| NJAPG00000018266    | 5.69       | 9.14e-18         | –                                           | –                |
| NJAPG00000026401    | 3.59       | 2.19e-18         | YGGT family                                 | S                |
| NJAPG00000037783    | 4.42       | 5.88e-17         | –                                           | –                |
| NJAPG00000038645    | 3.70       | 6.29e-19         | –                                           | –                |
| NJAPG00000043657    | 3.52       | 1.02e-12         | Chaperonin (HSP60) family                   | O                |
| NJAPG00000057475    | 4.28       | 5.79e-14         | Heat shock protein 70 family      

Table 04: Top 10 Downregulated Differently Expressed Genes
 
| **Gene ID**         | **log2FC** | **padj**        | **Description**                                                                 | **COG Category** |
|---------------------|------------|------------------|----------------------------------------------------------------------------------|------------------|
| NJAPG00000008120    | -4.04      | 3.31e-11         | –                                                                                | –                |
| NJAPG00000009797    | -5.80      | 1.93e-11         | ABC transporter A family member                                                 | I                |
| NJAPG00000019299    | -4.03      | 2.81e-12         | –                                                                                | –                |
| NJAPG00000019319    | -2.72      | 1.40e-12         | Protein CUP-SHAPED COTYLEDON (CUC1)                                             | K                |
| NJAPG00000023648    | -2.90      | 3.64e-11         | ABC transporter superfamily, ABCG, PDR subfamily                                | Q                |
| NJAPG00000034589    | -4.05      | 3.64e-11         | Remorin-like                                                                    | S                |
| NJAPG00000035133    | -3.66      | 1.00e-17         | Nucleobase-ascorbate transporter                                                | F                |
| NJAPG00000035980    | -2.66      | 7.31e-12         | –                                                                                | –                |
| NJAPG00000050314    | -6.31      | 2.03e-11         | WRKY Transcription Factor                                                       | K                |
| NJAPG00000053808    | -3.37      | 3.84e-11         | deSI-like protein At4g17486                                                     | S                |


### DESeq2 Analysis 
#### MA-Plot 

The MA plot shows the log2 fold changes in gene expression between different experimental conditions. In this plot, each point represents a gene, with the x-axis (A) showing the average expression level across conditions and the y-axis (M) displaying the log2 fold change. The separation between distinct groups of genes—such as "Highly Upregulated ", "Upregulated", "Highly downregulated, "Downregulated", "Weak or no change" and "Not significant"—are fairly visible.  

<img src="https://github.com/nimali-k/genomeAnalysis/blob/main/images/MA_PLot_DE.png" width="600" title="Figure 0 : MA plot"/>

#### Volcano Plot 

Volcano plot visualizes the expression differences between heat treatment and the control gene expressions with the x-axis representing the log2 fold change and the y-axis representing the p-value. The plot separates and visualizes the genes which are downregulated, upregulated or not significant. 

<img src="https://github.com/nimali-k/genomeAnalysis/blob/main/images/volcanoPlot_DE.png" width="600" title="Figure 0 : Volcano plot"/>

#### Heatmap 

Heatmap clusters the different expression levels of the top 10 upregulated and downregulated genes of the control and the treatment samples. 

<img src="https://github.com/nimali-k/genomeAnalysis/blob/main/images/Heatmap.png" width="600" title="Figure 0 : Heatmap plot"/>

#### PCA 

PCA (Principal Component Analysis) is a method that simplifies large datasets to show the main differences between groups. PCA analysis was used to compare gene expression in heat-treated and normal samples. The results showed that the two groups are clearly different, meaning heat treatment changes gene expression.

The first PCA component (PC1) explains 69% of the differences, which is good. But the second component (PC2) only explains 19%, meaning the separation isn’t as strong. This suggests that while heat treatment has a clear effect, other factors might also be involved. 
 
<img src="https://github.com/nimali-k/genomeAnalysis/blob/main/images/pca_DE_cropped.png" width="600" title="Figure 0 : PCA plot"/>


***
