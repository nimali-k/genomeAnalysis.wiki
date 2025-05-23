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

# To check assembly summary on bash 

awk 'BEGIN {
  total=0; n=0; max=0; min=1e12; covsum=0
}
!/^#/ {
  len=$2; cov=$3
  total += len
  covsum += cov
  if (len > max) max = len
  if (len < min) min = len
  n++
}
END {
  printf "Number of contigs: %d\n", n
  printf "Total assembly length: %.0f bp\n", total
  printf "Average contig length: %.0f bp\n", total/n
  printf "Longest contig: %d bp\n", max
  printf "Shortest contig: %d bp\n", min
  printf "Average coverage: %.1f×\n", covsum/n
}' assembly_info.txt

# to check how many circular and non circular 

awk '!/^#/ {
  if ($4 == "Y") circular++
  else if ($4 == "N") noncircular++
}
END {
  print "Circular contigs:", circular
  print "Non-circular contigs:", noncircular
}' assembly_info.txt
 
#extract braker.gff3 file content 

# Count predicted genes
grep -c -w "gene" braker.gff3

# Count transcripts (mRNA entries)
grep -c -w "mRNA" braker.gff3

# Count CDS features
grep -c -w "CDS" braker.gff3

# Count exons
grep -c -w "exon" braker.gff3
 






