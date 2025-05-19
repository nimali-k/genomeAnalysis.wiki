## BRAKER/BRAKER2 issues on annotation

1.Exceeded disk quota- It is a heavy file handling process with various copying and producing large temporary files , So moved the merging of bam files and 
   output directory to a temporary no-backup location

2.Augustus config path was providing a warning hence it is also sourced and configured path given in the no-backup temporary location as it failed once 
   copied to my home

3. Provided necessary permission to species folder in augustus-config as in the manual

   chmod a+w -R /proj/uppmax2025-3-3/nobackup/work/nimali/augustus_config/species

4. Copied the GeneMark key to the home directory as in the manual
   
   cp -vf /sw/bioinfo/GeneMark/4.68-es/snowy/gm_key $HOME/.gm_key

5.Braker didn't produce full protein sequences braker.aa or braker.codingseq
   
 create script and ran AGAT to produce the full amino acid sequences   

## JUICER for scaffolding

First load bioinfo -tools and then search for path

module show Juicer

/sw/mf/rackham/bioinfo-tools/pipelines/Juicer/2.0
