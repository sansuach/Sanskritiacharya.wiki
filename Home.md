First, I logged into the sphinx server and navigated to the analysis directory using the following command:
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

I created symbolic links to the raw FastQ files stored in the raw_data directory:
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
After generating the reports, I used scp (secure copy) to transfer the FastQC HTML files to my local Desktop:
```
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/1_fastqc/SRR6922141_fastqc.html /home/mobaxterm/Desktop/
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/1_fastqc/SRR6922185_fastqc.html /home/mobaxterm/Desktop/
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/1_fastqc/SRR6922187_fastqc.html /home/mobaxterm/Desktop/
scp sachar10@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/sachar10/1_fastqc/SRR6922236_fastqc.html /home/mobaxterm/Desktop/
```
I went back to the sachar10 directory and created a new directory called 2_skewer for running the Skewer tool, which is used for adapter trimming and quality filtering of FastQ files and cd into it:
cd 
