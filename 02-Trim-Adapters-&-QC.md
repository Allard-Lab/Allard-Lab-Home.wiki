# Trim Adapters and QC Raw Reads

> [←](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/01%20Setup.md) If you don't yet have the `transcriptomes` conda env you may need to [go back a step](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/01%20Setup.md).
> 
> → If you're done trimming, the next step is to [map reads to a genome (if you have a genome reference)](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Map%20and%20Count%20Reads.md), or to **proceed with *de novo* assembly** by [deciding which steps to include](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/Transcriptome%20Assembly%20Workflow%20Overview.md). If you already know you want to proceed with the [Rare Transcript Rescue Assembly](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/rescue_assembly/00%20Rescue%20Assembly.md), proceed directly to [that section](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/rescue_assembly/00%20Rescue%20Assembly.md). 

Sections:
- [Use the Pipeline Scripts](#pipeline-scripts) OR [Run TrimGalore! & FastQC Yourself](#run-trimgalore-yourself)
- [Evaluate your QC Results](#evaluating-your-qc-results)
---

## Pipeline Scripts
`TrimGalore!` is a wrapper around `cutadapt` and will automatically detect your adapters and trim them. It does a great job on default settings in most cases. This script takes an input directory of fastq files, automatically detects forward and reverse file pairs, and trims all the files on default settings in paired mode. 

### TrimGalore Script Usage
```less
Usage: bash run_trimgalore.sh -f fastq_dir -o output_dir [options]

Options:
  -f  Directory containing paired-end FASTQ files             (required)
  -o  Output directory for trimmed reads                      (required)
  -q  Phred quality cutoff (default: 20)
  -l  Minimum read length after trimming (default: 20)
  -t  Threads per job (default: 4)
  -m  Memory per job (default: 1G)
  --no-email  Suppress email notification
              Default: email sent automatically if ~/.forward is set

FASTQ file detection:
  R1/R2 pairs are auto-detected. Supported naming conventions:
    *_R1_001.fastq.gz / *_R2_001.fastq.gz   (standard Illumina)
    *_R1.fastq.gz     / *_R2.fastq.gz        (BBNorm output)
    *_val_1.fq.gz     / *_val_2.fq.gz        (TrimGalore output)
    *_1.fastq.gz      / *_2.fastq.gz         (numeric style)
    (same patterns with .fq.gz extension)

# TrimGalore
bash /n/data1/hms/cellbio/allard/lab/pipelines/trimming/run_trimgalore.sh \
    -f /path/to/raw_reads \
    -o /path/to/trimmed_output
```

### Example
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/trimming/run_trimgalore.sh \
    -f /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata \
    -o /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed
```


### MultiQC Script Usage
MultiQC creates a summary of all the FastQC files that you give it, which is helpful for quickly evaluating the quality of all your files at once. This script runs FastQC on all the trimmed files in your input directory, then runs MultiQC on them. 

```less
Usage: bash run_multiqc.sh -f fastq_dir -o output_dir [options]

Options:
  -f  Directory containing FASTQ files                        (required)
  -o  Output directory for FastQC reports and MultiQC report  (required)
  -t  Threads per FastQC task (default: 2)
  -m  Memory per FastQC task (default: 4G)
  --no-multiqc  Skip MultiQC aggregation step
  --no-email    Suppress email notification
                Default: email sent automatically if ~/.forward is set

FASTQ file detection:
  All FASTQ files in the input directory are processed.
  Supported extensions: .fq.gz  .fastq.gz  .fq  .fastq

# FastQC + MultiQC together (most common)
bash /n/data1/hms/cellbio/allard/lab/pipelines/trimming/run_multiqc.sh \
    -f /path/to/trimmed_reads \
    -o /path/to/fastqc_output

# FastQC only (skip MultiQC)
bash /n/data1/hms/cellbio/allard/lab/pipelines/trimming/run_multiqc.sh \
    -f /path/to/trimmed_reads \
    -o /path/to/fastqc_output \
    --no-multiqc

# MultiQC standalone on existing FastQC results
sbatch /n/data1/hms/cellbio/allard/lab/pipelines/trimming/run_multiqc.slurm \
    -f /path/to/fastqc_output \
    -o /path/to/fastqc_output
```

### Example
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/trimming/run_multiqc.sh \
    -f /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed \
    -o /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed/multiqc
```

---

## Evaluating Your QC Results

### Copy the MultiQC HTML file to your local computer
You can use FileZilla to copy the MultiQC Report (multiqc_report.html) to your local computer in order to view it. 


If you would prefer to copy the file using the terminal, you can use the following approach:
```
#cd into your working directory

#make sure the .html file was created
ls -lh multiqc_report.html

#run this for the filepath and copy the output
pwd
```

In a **new terminal window** that is **local to your computer** run the following command:
```bash
# replace the brackets {} with your relevant info
rsync -avz {YOUR_USERNAME}@o2.hms.harvard.edu:{PWD}/multiqc_report.html {LOCAL_DESTINATION}

#e.g. this is what mine looks like, which will save the file in my downloads folder (mac):
rsync -avz els8255@o2.hms.harvard.edu:/n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/00_fastq/trimmed/multiqc_report.html ~/Downloads/

# you can use scp if you prefer
scp {YOUR_USERNAME}@o2.hms.harvard.edu:{PWD}/multiqc_report.html {LOCAL_DESTINATION}
```
_Fun Trick_: if you drag and drop a folder from your computer into the terminal window, it will fill in the path to that location. So you just need to add a space after .html and then drag and drop to finish the command

### Interpreting Your MultiQC Results

#### ✅ **IMPORTANT**

- **Per base/sequence quality scores** - Want consistent, high quality (≥Q30)
- **Adapter content** - Should be minimal (especially if pre-trimmed)
- **GC content distribution** - Check for unusual biases
- **Mapping rates** - % of reads aligning to reference genome
- **Overrepresented sequences** - _This is where your chloroplast transcripts may appear_ (see below)

#### ❌ **Not Relevant for RNA-seq**

- **Sequence duplication levels** - High duplication is normal and expected in RNA-seq:
    - Highly expressed genes naturally have many identical reads
    - This isn't a quality issue (unlike in whole-genome sequencing)
    - This is biological, not technical artifact
- **N content** - Rarely an issue with modern sequencers

#### Common False Flags in `MultiQC`
- Sequence Length Distribution
- GC Content
- Overrepresented Sequences

#### Sequence Length Distribution
Will be falsely flagged by MultiQC, especially in mixed data (here I have a starve time course in *Elysia* + *Bryopsis*)
![](images/fastqc_sequence_length_distribution_plot.png)

Your data is fine if:
- ✅ Consistent across all samples
- ✅ Tight peak indicates clean library
- ✅ Minimal short reads (no degradation signal)
- ✅ Expected length for typical RNA-seq

#### GC Content
Same story, I have mixed slug and algae samples here and I see two distinct patterns in my GC content data. I double-checked that one pattern is consistently slug and one pattern is consistently algae. 
- All the samples peaking around 30% are slug
- All the other samples are algae
- This checks out - if this WASN'T the case, that would be cause for concern

![](images/fastqc_per_sequence_gc_content_plot.png)

#### Overrepresented Sequences
When we design RNA-seq experiments, even using bulk approaches, we are often trying to target a specific cell population. This means the overrepresentation is actually *the goal*. Take a look at my plot:
![](images/fastqc_overrepresented_sequences_plot.png)

What I see here is consistent patterns *within sample types* - In my 1-3month starve samples I have way more overrepresented sequences and in my seven-day starve (which is probably not that significant of a starve) has consistently lower overrepresentation. We expect overrepresentation in this dataset in general because of the presence of plastid cells, which are full of chloroplasts. The chloroplasts are going to skew the data strangely, so the presence of overrepresented sequences is not strange. 

---

## Run TrimGalore! Yourself
This is an *alternative* to using the pipeline scripts above (don't follow this section if you've already used the pipeline!). You can read more about the difference between these two approaches [here](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/Pipeline%20vs.%20Bare%20Minimum%20Scripts.md).

If you already trimmed and MultiQCed your reads, jump up to the [Evaluating your QC Results](#evaluating-your-qc-results) section.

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