First, I logged into the sphinx and navigated to the analysis directory using the following command:
```
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis/
```

I created a new directory named sachar10 within the analysis directory:
```
mkdir sachar10
cd sachar10
```

Inside sachar10, I set up a directory structure to store various analysis results. The first subdirectory I created was 1_fastqc, which will be used to store FastQC results and entered the directory:
```
mkdir 1_fastqc
cd 1_fastqc/
```

I created symbolic links to each of the raw FastQ files stored in the raw_data directory using the ln -s command :
```
ln -s ../../../raw_data/SRR6922141_1.fastq .
ln -s ../../../raw_data/SRR6922185_1.fastq .
ln -s ../../../raw_data/SRR6922187_1.fastq .
ln -s ../../../raw_data/SRR6922236_1.fastq .
```
To analyze the FastQ files, I loaded the FastQC software using Spack:
```
spack load fastqc
```
I then ran FastQC on the linked FastQ files to generate quality reports:
```
fastqc SRR6922141_1.fastq 
fastqc SRR6922185_1.fastq 
fastqc SRR6922187_1.fastq 
fastqc SRR6922236_1.fastq 
```
After generating the reports, I used scp (secure copy) to transfer the FastQC HTML files to my local Desktop for review:
```
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/1_fastqc/SRR6922141_1_fastqc.html /home/mobaxterm/Desktop/
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/1_fastqc/SRR6922185_1_fastqc.html /home/mobaxterm/Desktop/
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/1_fastqc/SRR6922187_1_fastqc.html /home/mobaxterm/Desktop/
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/1_fastqc/SRR6922236_1_fastqc.html /home/mobaxterm/Desktop/
```
I went back to the sachar10 directory and created a new directory called 2_skewer for running the Skewer, which is used for adapter trimming and quality filtering of FastQ files and cd into it:

```
mkdir 2_skewer
cd 2_skewer
```
 I then created symbolic links to the same raw data files in this directory:
```
ln -s /pickett_sphinx/teaching/EPP622_2024/test2/raw_data/SRR6922141_1.fastq .
ln -s /pickett_sphinx/teaching/EPP622_2024/test2/raw_data/SRR6922185_1.fastq .
ln -s /pickett_sphinx/teaching/EPP622_2024/test2/raw_data/SRR6922187_1.fastq .
ln -s /pickett_sphinx/teaching/EPP622_2024/test2/raw_data/SRR6922236_1.fastq .
```
Next, I moved on to trimming the raw sequence data using skewer. To trim all my sequence files in one go, I used a simple for loop. Here’s the command I used:
```
for filename in SRR69* 
do
  BASE=$( basename $filename | sed 's/.fastq//g') 
  echo $BASE 
  /sphinx_local/software/skewer/skewer 
  -t 2 -l 95 -Q 30 
  -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG 
  $filename -o $BASE 
done
```
After trimming the raw reads with skewer, I wanted to check the quality of the trimmed files using fastqc. To do this for all the trimmed files in the directory at once, I set up a simple for loop:
```
for filename in SRR69*-trimmed.fastq
do
  echo "Running fastqc on $filename"
  fastqc $filename
done
```
Then,I used scp (secure copy) to transfer the trimmed HTML files to my local Desktop for review:
```
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/2_skewer/SRR692141_1-trimmed_fastqc.html /home/mobaxterm/Desktop/
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/2_skewer/SRR6922185_1-trimmed_fastqc.html /home/mobaxterm/Desktop/
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/2_skewer/SRR6922187_1-trimmed_fastqc.html /home/mobaxterm/Desktop/
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/2_skewer/SRR6922236_1-trimmed_fastqc.html /home/mobaxterm/Desktop/
```
I went back to the sachar10 directory and created a new directory called 3_bwa to organize all the files and results related to BWA (Burrows-Wheeler Aligner) mapping.
```
mkdir 3_bwa
cd 3_bwa/
```

Then, I navigated to the directory containing the reference genome file which was downloaded and indexed and was provided in the lab wiki and came back to the 3_bwa directory. The reference genome acts as a template for mapping my reads.
```
cd /pickett_sphinx/teaching/EPP622_2024/raw_data/genome
```
First, I created a new directory called solenopsis_genome_index within my 3_bwa directory and I created symbolic links to the necessary genome files using for loops.This ensures that my workflow has access to the reference genome files without duplicating them
```
cd ../../test2/analysis/sachar10/3_bwa/
mkdir solenopsis_genome_index
cd 3_bwa/solenopsis_genome_index/
```
```
for filename in /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz*
do
    ln -s "$filename"
    echo "Created symbolic link for $filename"
done
```
Next, I changed back into my 3_bwa directory and symbolically linked all my trimmed fastq files from 2_skewer directory.
```
cd ../

for filename in ../2_skewer/SRR69*-trimmed.fastq
do
    ln -s "$filename"
done
```
Now, that all the trimmed fastq files are linked in my 3_bwa directory, for each of the linked trimmed FASTQ files, I perform mapping and sorting by installing BWA and Samtools. 
```
spack load bwa
spack load samtools@1.15.1
```

Here, I run BWA to align my trimmed reads (SRR69*.fastq) to the Solenopsis invicta reference genome. The bwa mem command performs the mapping, and samtools sort sorts the resulting alignments by genomic coordinates, creating a .bam file (Binary Alignment/Map) for each input FASTQ file.This  command handles basenames dynamically. By extracting the basename, I ensure that my sorted BAM files are named consistently, making them easier to identify.
``` 
for filename in SRR69*.fastq
do
basename=$(echo "$filename" | sed 's/.fastq//')
echo $filename
echo $basename
bwa mem -t 3 \
/pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz \
${basename}.fastq \
| samtools sort \
-@ 3 -m 4G \
-o ${basename}_sorted.bam
done
```
Next, I use samtools flagstat to calculate basic statistics for each BAM file. The .stats files summarize key metrics like:
Total number of reads
Number of primary mapped reads and supplementary reads
Percentage of properly paired reads
```
for filename in SRR69*_sorted.bam
 do
 samtools flagstat "$filename">"$filename.stats"
 echo $filename.stats
 done
```
```
samtools flagstat SRR6922141_1-trimmed_sorted.bam
samtools flagstat SRR6922185_1-trimmed_sorted.bam
samtools flagstat SRR6922187_1-trimmed_sorted.bam
samtools flagstat SRR6922236_1-trimmed_sorted.bam
```










