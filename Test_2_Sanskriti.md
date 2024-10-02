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
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/1_fastqc/SRR6922141_fastqc.html /home/mobaxterm/Desktop/
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/1_fastqc/SRR6922185_fastqc.html /home/mobaxterm/Desktop/
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/1_fastqc/SRR6922187_fastqc.html /home/mobaxterm/Desktop/
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/1_fastqc/SRR6922236_fastqc.html /home/mobaxterm/Desktop/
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
Next, I moved on to trimming the raw sequence data using skewer. To trim all my sequence files in one go, I used a simple for loop. Here’s the script I used:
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
scp [sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/2_skewer/SRR6922185_1-trimmed_fastqc.html /home/mobaxterm/Desktop/
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/2_skewer/SRR6922187_1-trimmed_fastqc.html /home/mobaxterm/Desktop/
scp [sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/2_skewer/SRR6922236_1-trimmed_fastqc.html /home/mobaxterm/Desktop/](mailto:sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/2_skewer/SRR6922236_1-trimmed_fastqc.html%20/home/mobaxterm/Desktop/)
```





