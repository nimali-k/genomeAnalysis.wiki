#To view a bam file content -> less will allow to see the content 
#It's worth it to use samtools view in conjunction with less, which lets you scroll through the output rows and columns without your terminal trying to print a whole bam file. 

samtools view -h aligned.bam | less

