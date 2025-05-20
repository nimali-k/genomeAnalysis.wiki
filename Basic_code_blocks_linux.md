#SSH with graphical interface 

ssh -AX youusername@rackham.uppmax.uu.se

#create an interactive session 

interactive -A uppmax2025-2-288 -M snowy -t 02:00:00 

#copy files from local machine to uppmax  

scp  "E:\MScUppsala\Sem2\GA\Project_lab\results\polish_assembly.sh" nimkup@rackham.uppmax.uu.se:/domus/h1/nimkup/genomeAnalysis/codes/

#copy from uppmax to local file

scp -r nimkup@rackham.uppmax.uu.se:/domus/h1/nimkup/genomeAnalysis/results/trim_result "E:/MScUppsala/Sem2/GA/Project_lab/results/trimmed_reads_quality/"

#To view a bam file content -> less will allow to see the content
 
#It's worth it to use samtools view in conjunction with less, which lets you scroll through the output rows and columns without your terminal trying to print a whole bam file. 

samtools view -h aligned.bam | less 

#Check disk files in human readable format
 
du -sh * | sort -h

ls -lh 

Copy files 

 scp -r nimkup@rackham.uppmax.uu.se:/domus/h1/nimkup/genomeAnalysis/results/eggnog_results2/ "E:/MScUppsala/Sem2/GA/Project_lab/results/feature_count_all/"



