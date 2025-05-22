 
### Chromosome-level genome assembly of _Niphotrichum japonicum_ provides new insights into heat stress responses in mosses 

Zhou X, Peng T, Zeng Y, Cai Y, Zuo Q,Zhang L, Dong S and Liu Y (2023)Chromosome-level genome assembly of _Niphotrichum japonicum_ provides new insights into heat stress responses in mosses. Front. Plant Sci. 14:1271357. doi: 10.3389/fpls.2023.1271357

## Summary of Paper  

The moss species _Niphotrichum japonicum_ is highly resilient to extreme heat and drought conditions, making it an ideal model for studying genes involved in stress tolerance. Understanding these genes could provide valuable insights for developing crops with enhanced resilience.

In the study by Zhou et al., the genome of _N. japonicum_ was assembled to identify heat-resistant gene expressions. The assembled genome was 191.61 MB in size and consisted of 14 pseudochromosomes, constructed using Nanopore long reads and Hi-C scaffolding. The genome exhibited high synteny, except for the sex chromosome, and the researchers identified 10,019 unique genes that may contribute to stress resilience. Among these, 37.44% showed differential expression under heat stress.

Additionally, the study found an upregulation of heat shock proteins (HSPs), late embryogenesis abundant (LEA) proteins, and reactive oxygen species (ROS) scavenging genes. In contrast, pentatricopeptide repeat (PPR) genes, which play a role in photosynthesis, were downregulated under heat stress. The authors also observed evidence of whole-genome duplication (WGD), shared with _Physcomitrium patens_, and high gene duplication rates in sex chromosomes. Some of these duplicated genes exhibited functional divergence in response to heat stress.

For functional and structural characteristics, the authors reported that clusters of heat-responsive genes formed co-regulated islands. Additionally, weighted gene correlation network analysis (WGCNA) identified hub genes associated with heat resistance.

## Aim of the project
 
This project aims to assemble a chromosome-level sequence (chromosome 3) of Niphotrichum japonicum and analyze gene expression levels related to adaptation to harsh environments, such as high heat and drought. Various assemblers and parameters will be used for this analysis.

Additionally, the project seeks to create a chloroplast-level assembly and annotate the genome to identify specific genes associated with these adaptive traits.

## Materials and Methods  

### Steps 

* First, filtered nanopore reads(for chromosome 3) will be downloaded to UPPMAX and it will be checked for quality using FASTQC analysis.
* Reads will then be assembled using Flye De Novo assembler at UPPMAX. This can be a bottleneck step as it require more computational time and power.
* Overall assembly quality will then be assessed using QUAST tool available at UPPMAX. Once assembly quality measured then, parameters will be finetuned for high performance and comparison analysis for various assemblers
* Once the assemble is of accepted quality(Higher N50, fewer contigs), it can then be polished with extracted Illumina reads from the repository(mentioned on the data section)  responsible for chromosome 3 using Pilon software tool available at UPPMAX. Pilon software can be used to identify the inconsistencies between the input genome and mapped reads(alignment of short reads. This is a crucial step and need to be completed with higher accuracy as this assembly will be vital for all future analyses.  
* To predict genomes accurately, screening the DNA sequences and detecting repeats and low complexity regions is of vital importance and RepeatMasker can be used for this purpose. Both soft masking(i:e: repeat regions to lower case letters and other regions to upper case letter) and hard masking(i.e: replacing letters in repetitive regions by the letter N for unknown sequence) has to be performed. 
* Overall assembly quality will then be assessed using QUAST tool available at UPPMAX. MUMmerplot will also be used to compare the assemblies by ploting the dotplots.
* Once the quality is measured the structural and functional annotation on the genome can be performed using BREAKER or EggNoGMapper
* Differential expression analysis can be performed with several steps : 
    * Read count calculation by DESeq2 package in R Bioconducter to to estimate variance-mean dependence in the counted reads against gene features under different heat conditions, and test for differential expression based. 
    * Genome visualization using IGV tool and Artemis Comparison Tool (ACT) 
    * RNA mapping 

### Data 

Data used for the project available at National Genomics Data Center (NGDC; https://ngdc.cncb.ac.cn/bioproject/) under the the BioProject accession number PRJCA017860 and figshare (https://figshare.com/) data repository (doi: 10.6084/m9.figshare.23573514)  

## Timeline
 
### Basic Analysis 

| Task  | Start Date | End Date | Time(hrs)| Software/Tools|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| Create GitHub Repository and Link to UPPMAX| April 1| April 2 | 2 | GitHub|
| Download data and complete the initial project plan|  April 2 | April 3| 5| GitHub Wiki|
| Reads Pre-processing and quality check | April 3  | April 10| 5| Trimmomatic, FastQC |
| De Novo Genome assembly of Nanopore reads| April 3| April 10| 10-12| Flye |
| Assembly quality assessment | April 17| April 20 | 5| BUSCO, QUAST |
| Polish the assembly with Illumina reads | April 10 | April 17| 10 | Pilon |
| Repeat Masking the assembly for repeats and inconsitency | April 17 | April 20| 5 | RpeatMasker |
| Structural and functional annotation | April 17 | May 1st| 10 |BRAKER,EggNOGmapper|
| Differential expression analysis (including different comparisons- FeatureCounts, DeSeq2, GeneEnrichment) | May 1st | May 15 | 15 | BWA, SAMTools,DESeq2 |
| Complete project documentation with answers, prepare presentation and submit the project | May 15 | May 23 | 15 | GitHub Wiki, PowerPoint |


### Extra Analysis 

| Task  | Start Date | End Date | Time(hrs)| Software/Tools|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| Assemble the genome with different assemblers or parameters | May 8 | May 15 | 20 | Flye,Canu|
| Evaluate the assemblers | May 8 | May 20| 5 | Mercury, MUMmerplot|
| Genome scaffolding | May 8 | May 22| 5 |YAHS|
| Assemble and annotate the chloroplast genome | May 10 | May 22| 10 | Metabat, GetOrganelle, BRAKER |
 

## Workflow 

!['Figure 01 : Project workflow'](https://github.com/nimali-k/GA_1MB462nimk/blob/main/images/workflow.png)






 
