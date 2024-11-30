In this wiki, I will document the steps I took to analyze genomic data for the Morning Glory project using various bioinformatics tools on the ISAAC server.I began by creating a directory structure on the ISAAC server to organize my files. I navigated to the analysis directory:
```
/lustre/isaac/proj/UTK0318/final_project/analysis
```
Next, I created and entered the necessary subdirectories:
```
mkdir sachar10
cd sachar10
mkdir morning_glory 
cd morning_glory
mkdir fastq_files 
cd fastq_files
```
I uploaded my sequencing data from my local computer to the server. I used scp to transfer the files from my local desktop environment to the appropriate directory on ISAAC:

```
scp -r /home/mobaxterm/Desktop/Fastq_Sankriti/fastq_files/ sachar10@login.isaac.utk.edu:/lustre/isaac/proj/UTK0318/final_project/analysis/sachar10/morning_glory/fastq_files
```
On the ISAAC server, I used FastQC to assess the quality of my FASTQ files:
```
module load gcc/10.2.0
fastqc *.fastq.gz -o quality_reports
```
I downloaded the quality reports to my local desktop for review:
```
scp -r sachar10@dtn1.isaac.utk.edu:/lustre/isaac/proj/UTK0318/final_project/analysis/sachar10/morning_glory/fastq_files/quality_reports/*fastqc.html /home/mobaxterm/Desktop/Fastq_Sankriti/quality_reports
```
On the ISAAC server, I used FastQC to assess the quality of my FASTQ files:

```
module load gcc/10.2.0
fastqc *.fastq.gz -o quality_reports
```
I downloaded the quality reports to my local desktop for review:

```
scp -r sachar10@dtn1.isaac.utk.edu:/lustre/isaac/proj/UTK0318/final_project/analysis/sachar10/morning_glory/fastq_files/quality_reports/*fastqc.html /home/mobaxterm/Desktop/Fastq_Sankriti/quality_reports
```
Upon reviewing the quality reports, I noticed that the sequence quality was low, which could lead to errors in downstream analyses. Therefore, I proceeded with trimming the low-quality reads to improve the overall quality of the data.
To save space, I gzipped the FASTQ files:

```
gzip *.fastq
```
After gzipping the files, I moved up two directories to prepare for trimming and I created a directory for Trimmomatic and navigated into it:

```
cd ../../
mkdir trimmomatic 
cd trimmomatic
```
I linked the gzipped FASTQ files to the Trimmomatic directory:

```
ln -s /lustre/isaac/proj/UTK0318/final_project/analysis/sachar10/morning_glory/fastq_files/*.fastq.gz .
```
I also copied the adapter file and the Trimmomatic JAR file from my local computer:

```
scp -r /home/mobaxterm/Desktop/TruSeq3-SE.fa sachar10@login.isaac.utk.edu:/lustre/isaac/proj/UTK0318/final_project/analysis/sachar10/morning_glory/trimmomatic
scp -r /home/mobaxterm/Desktop/trimmomatic-0.39.jar sachar10@login.isaac.utk.edu:/lustre/isaac/proj/UTK0318/final_project/analysis/sachar10/morning_glory/trimmomatic
```
I created a directory for the trimmed output ``mkdir trimmed_output`` and then wrote a SLURM script ``nano trimmed.qsh`` to use Trimmomatic for trimming low-quality reads:

```
#!/bin/bash
#SBATCH -J trimmed_fastq
#SBATCH --nodes=1
#SBATCH --cpus-per-task=4
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 02:00:00
#SBATCH --mem=16G
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sachar10@vols.utk.edu
#SBATCH --output=R-%x.%j.out
#SBATCH --error=R-%x.%j.err

# Load the module for Trimmomatic
module load trimmomatic/0.39

# Input and Output Directories
INPUT_DIR="/lustre/isaac/proj/UTK0318/final_project/analysis/sachar10/morning_glory/trimmomatic"
OUTPUT_DIR="/lustre/isaac/proj/UTK0318/final_project/analysis/sachar10/morning_glory/trimmomatic/trimmed_output"

# Loop through all fastq.gz files and process with Trimmomatic
for FILE in "$INPUT_DIR"/*.fastq.gz; do
  BASENAME=$(basename "$FILE" .fastq.gz)
  echo "Processing $FILE..." >> "$OUTPUT_DIR/processing_log.txt"

# Run Trimmomatic
  if java -jar /lustre/isaac/proj/UTK0318/final_project/analysis/sachar10/morning_glory/trimmomatic/trimmomatic-0.39.jar SE -phred33 \
    "$FILE" "$OUTPUT_DIR/${BASENAME}_trimmed.fastq.gz" \
    ILLUMINACLIP:/path/to/TruSeq3-SE.fa:2:30:10 \
    LEADING:5 TRAILING:5 SLIDINGWINDOW:4:20 MINLEN:50 \
    -trimlog "$OUTPUT_DIR/${BASENAME}_trimlog.txt"; then
    echo "Successfully processed $FILE" >> "$OUTPUT_DIR/processing_log.txt"
  else
    echo "Failed to process $FILE" >> "$OUTPUT_DIR/processing_log.txt"
  fi
done
```
