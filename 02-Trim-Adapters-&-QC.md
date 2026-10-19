> [[←|01 Transcriptomics Setup]] If you don't yet have the `transcriptomes` conda env you may need to [[go back a step|01 Transcriptomics Setup]].
> 
> → If you're done trimming, the next step is to [map reads to a genome (if you have a genome reference)](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Map%20and%20Count%20Reads.md), or to **proceed with *de novo* assembly** by [deciding which steps to include](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/Transcriptome%20Assembly%20Workflow%20Overview.md). If you already know you want to proceed with the [[Rare Transcript Rescue Assembly|04b (Rescue) Assembly]], proceed directly to [[that section|04b (Rescue) Assembly]]. 

## Trimming and Checking Read Quality
In this step, you will trim the adapters off the raw reads received from the sequencing company. You will then run multiQC to evaluate the quality of multiple samples at once. If you need help interpreting your MultiQC results (or FastQC results), refer to this section: [[Evaluate QC Results]].

The pipeline scripts referenced here will process all the files in an input directory. For bare bones scripts you can run yourself, see [[02 Basic Scripts]]. 

## Trimming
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
