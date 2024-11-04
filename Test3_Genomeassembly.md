## **Flye**
I moved to the base directory where the analysis will be performed.
```
cd /lustre/isaac/proj/UTK0318/test3/analysis/
```
I created a directory called sachar10 for the current analysis and moved into it.
```
mkdir sachar10
cd sachar10
```
I created a subdirectory flye_assembly for storing files related to the genome assembly.
```
mkdir flye_assembly
cd flye_assembly
```
I created a new Conda environment named flye and installed Flye from the Bioconda channel. Then, I activated the environment to use Flye.
```
conda create -n flye bioconda::flye
conda activate flye
```
I created symbolic links to the raw sequencing data from the citrus project, enabling easy access in the current directory.
```
ln -s /lustre/isaac/proj/UTK0318/test3/raw_data/citrus/* .
```
I created a new SLURM script called genome_assembly.qsh using the nano editor.
```
nano genome_assembly.qsh
```
Contents of genome_assembly.qsh:
```
#!/bin/bash
#SBATCH -J flye_assembly
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 02:00:00
#SBATCH --mem=32G
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sachar10@vols.utk.edu

# Load conda environment
eval "$(conda shell.bash hook)"
conda activate flye

nano_reads="microcitrus_australasica_nanopore.4.fastq"
genome_size="337m"
output_dir="flye_output"

# Step 1: Genome Assembly using FLYE
echo "Starting genome assembly with FLYE"
flye --nano-raw $nano_reads \
     --out-dir $output_dir \
     --genome-size $genome_size \
     --threads 10

echo "Genome assembly with FLYE completed"
```

This SLURM script specifies the job parameters, loads the Flye environment, and runs the Flye assembler on the specified nanopore reads. The genome size is set to 337 Mb, which is the estimated size of Microcitrus australasica.

I submitted the SLURM job script for execution
```
sbatch genome_assembly.qsh
```
I checked the status of my SLURM jobs using the squeue command
```
squeue -u sachar10
```

