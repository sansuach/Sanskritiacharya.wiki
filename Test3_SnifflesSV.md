I started by changing to my working directory on the ISAAC server where I want to perform my analysis.
```
cd /lustre/isaac/proj/UTK0318/test3/analysis/sachar10/
```
I created a directory specifically for the Sniffles output to keep files organized, and I entered the Sniffles directory to perform the setup and analysis within this folder.
```
mkdir sniffles_sv
cd sniffles_sv
```
I created a new Conda environment called Sniffles for isolating Sniffles and its dependencies and activated this environment to use Sniffles and associated tools
```
conda create -n sniffles bioconda::sniffles
conda activate sniffles
```

I created symbolic links to the BAM file, BAM index, and reference genome, which are required inputs for Sniffles.
```
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/analysis/sachar10/2_minimap2/CherBrave_Run1.bam
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/analysis/sachar10/2_minimap2/CherBrave_Run1.bam.bai
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/AppSpring_1.0.0_Hap1.Chr11.fasta
```
Using nano, I create a Slurm script ``snifflessv.qsh`` to submit the Sniffles job on the ISAAC server.
```
nano snifflessv.qsh
```
Inside the file, I add the following content:

```
#!/bin/bash
#SBATCH -J sniffles_sv_calling
#SBATCH --nodes=1
#SBATCH --cpus-per-task=11
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 01:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=sachar10@vols.utk.edu

# Activate conda environment with Sniffles
eval "$(conda shell.bash hook)" conda activate sniffles

# Create an output directory if it doesn't exist
mkdir -p sniffles_tmp

# Run Sniffles for SV calling
sniffles -m CherBrave_Run1.bam \
         -v CherBrave_Run1.gt.vcf \
         -t 10 \
         -r AppSpring_1.0.0_Hap1.Chr11.fasta

# Move the output VCF file to the temporary directory
mv CherBrave_Run1.gt.vcf ./sniffles_tmp/
```
I submitted the job to the ISAAC server using:
```
sbatch snifflessv.qsh
```