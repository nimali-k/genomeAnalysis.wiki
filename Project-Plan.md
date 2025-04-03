 
### Chromosome-level genome assembly of _Niphotrichum japonicum_ provides new insights into heat stress responses in mosses 

Zhou X, Peng T, Zeng Y, Cai Y, Zuo Q,Zhang L, Dong S and Liu Y (2023)Chromosome-level genome assembly of _Niphotrichum japonicum_ provides new insights into heat stress responses in mosses. Front. Plant Sci. 14:1271357. doi: 10.3389/fpls.2023.1271357

## Introduction  

_Niphotrichum japonicum_ moss species which are resilient to high heat and drought conditions is a good species to study the genes capable of withstanding these harsh conditions, thereby providing knowledge to develop crops with high resilience. Zhou et. all in their study to identify these heat resistant gene expressions assembled the genome of size 191.61 MB with 14 pseudochromosomes using Nanopre long reads and Hi-C scaffolding. The genome was highly syntenic except for the sex chromosome and they managed to identify 10,019 unique genes which may contribute to resilience. From the genes they identified that 37.44% of genes showed differential expression under heat stress. 

Additionally, upregulation of heat shock proteins(HSPs), late embryogenesis abundant(LEA) proteins, and reactive oxygen species(ROS) scavenging genes and downregulation of pentatricopeptide repeat (PPR) genes involved in photosynthesis were identified. Authors observed that whole-genome duplication(WGD) event has shared with _Physcomitrium patens_ and high gene duplication rates in sex chromosomes with certain duplicated genes showing functional divergence under heat stress. 
For functional and structural behaviours authors states that clusters of heat-responsive genes suggest co-regulated islands and the hub genes found by weighted gene correlation network analysis(WGCNA) analysis linked to heat resistance.

## Aim of the project
 
This project aims to assemble a chromosome-level sequence (chromosome 3) of Niphotrichum japonicum and analyze gene expression levels related to adaptation to harsh environments, such as high heat and drought. Various assemblers and parameters will be used for this analysis.

Additionally, the project seeks to create a chloroplast-level assembly and annotate the genome to identify specific genes associated with these adaptive traits.

## Materials and Methods  

### Data 

Nanopore long reads available at 

## Timeline
 
### Basic Analysis 

| Task  | Start Date | End Date | Time(hrs)| Software/Tools|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| Create GitHub Repository and Link to UPPMAX| April 1| April 2 | 2 | GitHub|
| Download data and complete the initial project plan|  April 2 | April 3| 5| GitHub Wiki|
| Reads Pre-processing and quality check | April 3  | April 10| 5| Trimmomatic, FastQC |
| De Novo Genome assembly of Nanopore reads| April 3| April 10| 10-12| Flye |
| Polish the assembly with Illumina reads | April 10 | April 17| 10 | Pilon |
| Assembly quality assessment | April 17| April 20 | 5| BUSCO, QUAST |
| Structural and functional annotation | April 17 | May 1st| 10 |BRAKER,EggNOGmapper|
| Differential expression analysis (including different comparisons) | May 1st | May 15 | 15 | BWA, SAMTools,DESeq2,Htseq |
| Complete project documentation with answers, prepare presentation and submit the project | May 15 | May 23 | 15 | GitHub Wiki, PowerPoint |


### Extra Analysis 

| Task  | Start Date | End Date | Time(hrs)| Software/Tools|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| Assemble the genome with different assemblers or parameters | April 10 | April 30 | 20 | Flye,Canu|
| Evaluate the assemblers | April 10 | April 30| 5 | Mercury, MUMmerplot|
| Assemble and annotate the chloroplast genome | April 27 | May 15| 10 | Metabat, GetOrganelle, BRAKER |
 

## Workflow 

### Differential expression analysis

## Data Management



 
