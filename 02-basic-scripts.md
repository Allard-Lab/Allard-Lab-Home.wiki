## Run TrimGalore! Yourself
This is an *alternative* to using the pipeline scripts above (don't follow this section if you've already used the pipeline!). You can read more about the difference between these two approaches [here](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/Pipeline%20vs.%20Bare%20Minimum%20Scripts.md).

If you already trimmed and MultiQCed your reads, jump up to the [[evaluating your QC results | Evaluate QC Results]] section.

### Run a Single Job
If you want, you can run TrimGalore! on one set of reads to make sure it's working:
```bash
#Run one to check that it's working
conda activate transcriptomes

trim_galore -o trimmed/ --paired Bp1_R1_001.fastq.gz Bp1_R2_001.fastq.gz
```

### Running Things in Parallel
For ease, make a list of all your files
```bash
ls *.fastq.gz | cut -d'_' -f1 | sort -u > sample.list

#if you want to double-check
cat sample.list
```

Trim with `TrimGalore` and use `MultiQC` to check QC on all trimmed files at once

Create a `trimgalore.sh` file:
```bash
#!/bin/bash
#SBATCH --job-name=trim_galore
#SBATCH -p short             # O2 partition (short = <12 hrs)
#SBATCH -c 4                 # max cores per job (4 is good for <10gb)
#SBATCH --mem=1G             # Memory per sample
#SBATCH --time=4:00:00      # time limit (4hrs)
#SBATCH --output=logs/trim_%A_%a.out
#SBATCH --error=logs/trim_%A_%a.err

# Initialize conda for bash shell 
source "$(conda info --base)/etc/profile.d/conda.sh"

# Activate your environment 
conda activate transcriptomes

# Get sample name from line number
SAMPLE=$(sed -n "${SLURM_ARRAY_TASK_ID}p" sample.list)

# Run trim_galore
trim_galore \
    -o trimmed/ \
    --paired \
    --cores 4 \
    ${SAMPLE}_R1_001.fastq.gz \
    ${SAMPLE}_R2_001.fastq.gz

conda deactivate
```

Add the following lines (with your actual email address of course) to be notified when your job finishes. 
```
#SBATCH --mail-user=<first_last@hms.harvard.edu>
#SBATCH --mail-type=END,FAIL
```

Run as an array - all the jobs will be submitted together. This code automatically calculates how many jobs to run based on the number of lines in the sample.list file you made earlier.

They will be scheduled by SLURM, so they may not all run at once, but if the resources are available they probably will:
```bash
# Create directories
mkdir -p logs trimmed

# Submit all at once
N=$(wc -l < sample.list)
sbatch --array=1-${N} trimgalore.sh

#to see what's going on with your job:
squeue -u $USER
```
While the jobs are queued you will see a single job with `ST` = `PD`. When they start they will appear as individual jobs with `ST` = `R`

### Check Quality with MultiQC
TrimGalore first creates intermediate trimmed files before validating that R1/R2 pairs still match. You will know it is truly done when you see files that end with `_val_1` and `_val_2` (these are the final output files). 

`cd trimmed` and take a look at your files - does everything look good? 

Copy the script below and save it as `multiqc.slurm` in your trimmed directory. 

```bash
#!/bin/bash
#SBATCH --job-name=multiqc
#SBATCH -c 20
#SBATCH --mem=8G
#SBATCH --time=1:00:00
#SBATCH -p short
#SBATCH --output=out_fastqc/logs/fastqc.out

source "$(conda info --base)/etc/profile.d/conda.sh"
conda activate transcriptomes

# Run FastQC on all trimmed FASTQs in parallel
# -j 20 matches --cpus-per-task above
# -t 1 per fastqc instance (parallelism comes from GNU parallel, not fastqc)
# Edit the glob if your files use a different naming convention
parallel -j 20 fastqc -o out_fastqc/ -t 1 ::: *_val_*.fq.gz

# Run MultiQC to aggregate all FastQC reports
multiqc out_fastqc/ -o ./
conda deactivate
```

Run FastQC and MultiQC
```bash
#navigate to your trimmed dir
cd trimmed/

#open the text editor and save the multiqc.slurm script, if you haven't already
nano

# Create the output and log directory
mkdir -p out_fastqc/logs

#run the command
sbatch multiqc.slurm
```