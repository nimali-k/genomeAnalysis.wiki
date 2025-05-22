
## Raw data and symbolic links 
 
Raw data for the projects are very large(Total of 89 GB) hence they were copied as symbolic links from the shared project data folder at UPPMAX.  


<!--!['Figure 01 : Original Data'](https://github.com/nimali-k/genomeAnalysis/blob/main/images/OriginalData.jpg)-->
<img src="https://github.com/nimali-k/genomeAnalysis/blob/main/images/OriginalData.jpg" title="Figure 01 : Original Data" width="400"/>
<img src="https://github.com/nimali-k/genomeAnalysis/blob/main/images/symlinks_data.jpg" title="Figure 01 : Symbolic Data" width="400"/>
<!--!['Figure 02: Symbolic links'](https://github.com/nimali-k/genomeAnalysis/blob/main/images/symlinks_data.jpg)-->

The reads were generated using Illumina and Oxford-Nanopore sequencing to be used at various stages of the analysis pipeline to fulfil the various requirements of the initial data. Cleaned Nanopore reads were used for the assembly and the assembly was polished with Illumina raw sequence reads(See Polishing section). Illumina Hi-C data were used for scaffolding of the assembled genome.
                                                        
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

### BUSCO Summary 

| Metric                              | Value                        |
|-----------------------------------|------------------------------|
| **Complete BUSCOs (C)**            | 9.4% (152 genes)             |
| └─ Single-copy (S)                 | 9.0% (146 genes)             |
| └─ Duplicated (D)                  | 0.4% (6 genes)               |
| **Fragmented BUSCOs (F)**          | 0.4% (7 genes)               |
| **Missing BUSCOs (M)**             | 90.2% (1455 genes)           |
| **Total BUSCO groups searched (n)**| 1614                         |
| **Genes with internal stop codons**| 6                            | 

### Assembly Stats Summary

| Metric         | Value         |
|----------------|---------------|
| Contigs        | 57            |
| Total Length   | 17,083,225 bp |
| N50            | 1 Mb          |
| Percent Gaps   | 0%            |

## Repeat Masking the assembly for repeats and inconsistency

A custom library for a _N.japonicum_ species was built using RepeatModeller before using the RepeatMasker to identify repetitive regions specific to the species. Repeat masker then used as a tool to locate and mark the repetitive regions of the polished genome and it will be passed to the annotation with Braker and EggNoG mapper.  

## Structural and functional annotation 

## Differential expression analysis

### Feature Counts

### DESeq2 Analysis 
#### MA-Plot 

<img src="https://github.com/nimali-k/genomeAnalysis/blob/main/images/MA_PLot_DE.png" width="600" title="Figure 0 : MA plot"/>

#### Volcano Plot 

<img src="https://github.com/nimali-k/genomeAnalysis/blob/main/images/volcanoPlot_DE.png" width="600" title="Figure 0 : Volcano plot"/>

#### Heatmap 

<img src="https://github.com/nimali-k/genomeAnalysis/blob/main/images/Heatmap.png" width="600" title="Figure 0 : Heatmap plot"/>

#### PCA 

<img src="https://github.com/nimali-k/genomeAnalysis/blob/main/images/pca_DE.png" width="600" title="Figure 0 : PCA plot"/>

## References 




