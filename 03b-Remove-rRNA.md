# Detecting and Removing rRNA from Sequencing Reads
> [←](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/02%20Trim%20Adapters%20and%20QC.md) Make sure you have already trimmed the adapters off your reads. If you have not, [go back a step](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/02%20Trim%20Adapters%20and%20QC.md).
> 
> [→](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/rescue_assembly/03%20Pre-Normalization%20for%20the%20Rescue%20Assembly.md) If you have already removed rRNA from your reads, you can proceed to the [next step](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/rescue_assembly/03%20Pre-Normalization%20for%20the%20Rescue%20Assembly.md). 

## Install SortMeRNA
```bash
# deactivate any active conda environments and return to base
conda activate

# create a new env
conda create sortmerna

# activate it
conda activate sortmerna

#install program and dependencies
conda install sortmerna

# clear conda envs again
conda activate
```

## Run the Assessment Script
The `rrna_quantify.sh` script takes individual fastq files or an input directory with multiple files in it. This script will quantify rRNA fraction in RNA-seq reads using SortMeRNA and output new fastq files, one with all identified rRNA reads and one with rRNA reads removed for each sample. The script will also create a `*rrna_summary.txt` file for each sample that reports how much rRNA was detected. 

### Usage
You do not need to provide a sample_list with the directory because this script will run on every replicate file separately.

```less
Usage: bash rrna_quantify.sh [-1 r1.fq.gz] [-s sample] [-o outdir] [options]
       bash rrna_quantify.sh [-i input_dir] [-o outdir] [options]

Options:
  -1, --reads1      Forward/single-end reads (FASTQ or FASTQ.gz)    (required, single mode)
  -2, --reads2      Reverse reads                                    (optional, single PE mode)
  -s, --sample      Sample name / output file prefix                 (required, single mode)
  -i, --input-dir   Directory of reads for batch mode                (required, batch mode)
  -o, --outdir      Output directory                                 (required)
  -e, --conda-env   Conda environment                                (default: sortmerna)
  -d, --db          Database FASTA or directory of *.fasta files     (default: Allard lab smr_v4.3)
  -h, --help        Print full help and exit

FASTQ file detection (batch mode):
  Files are matched using the patterns: *_R1_* or *_val_1.*
  Anything before, after, or between sample name and read tag is allowed.
  Supported extensions: .fq  .fastq  .fq.gz  .fastq.gz

Restart behavior:
  Resubmit the same command — prior run state is detected automatically.
    Merged outputs exist       → skip to counting only
    Complete chunks            → merge only (no re-alignment)
    Incomplete/no chunks       → remove partial chunks, SortMeRNA resumes from kvdb

Outputs (per sample) — written to <outdir>/<sample>_rrna_quant/
  <sample>_rrna_summary.txt          Human-readable report
  <sample>_sortmerna.log             Full SortMeRNA log
  <sample>_rRNA_fwd/rev.fq.gz        rRNA reads
  <sample>_non_rRNA_fwd/rev.fq.gz    Non-rRNA reads
  Shared index cache → <outdir>/sortmerna_idx_cache/
  SLURM logs        → <outdir>/logs/
```

### Example
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/rrna/rrna_quantify.sh \
    -i /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed \
    -o /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed/rrna_assess
```

Here is an example of the report:
```less
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 rRNA Quantification Report — Es002pB-UDI08
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 Date      : 2026-07-21 01:39:58
 Sample    : Es002pB-UDI08
 Mode      : Paired-end
 Threads   : 12
 R1        : /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed/Es002pB-UDI08_R1_001_val_1.fq.gz
 R2        : /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed/Es002pB-UDI08_R2_001_val_2.fq.gz
 Database  : smr_v4.3_default_db.fasta

 Category                Count (read pairs)   Fraction
 ─────────────────────────────────────────────────────────
 Total                          84364265   100.00%
 rRNA                           23540996    27.90%
 non-rRNA                       60823269    72.10%
 ─────────────────────────────────────────────────────────
```
This sample had almost 28% rRNA reads (that's 23M reads of the total 84M for that sample!). High rRNA fraction is actually a “worst case” input for most RNA de novo assemblers. Trinity is particularly sensitive because of how it builds and partitions the de Bruijn graph. With very high depth, even a small per-base error rate generates an enormous number of erroneous k-mers. In a de Bruijn graph this shows up as many spurious tips/bubbles/branches around the true rRNA path. Trinity must store, count, traverse, clean, and evaluate these erroneous k-mers, which translates to huge RAM requirements and long runtimes. 

It's best to proceed by removing and rRNA in your reads before attempting a de novo assembly. If you are leery about removing these reads entirely, you can evaluate them (WIP) to convince yourself they are rRNA, or you can even assemble them separately (WIP) and add them back into your assembly. 

## Using rRNA-free transcripts
Output from the rrna_quantify.sh:
```less
Es001pB-UDI04_non_rRNA_fwd.fq.gz  Es002pB-UDI08_non_rRNA_fwd.fq.gz
Es001pB-UDI04_non_rRNA_rev.fq.gz  Es002pB-UDI08_non_rRNA_rev.fq.gz
Es001pB-UDI04_rRNA_fwd.fq.gz      Es002pB-UDI08_rRNA_fwd.fq.gz
Es001pB-UDI04_rRNA_rev.fq.gz      Es002pB-UDI08_rRNA_rev.fq.gz
```

You just need to save the non_rRNA files to a new working directory, which will be used as the input for downstream steps. You will also re-name these files so that the naming convention matches the expectation of downstream scripts.
```bash
# copy to new working dir
mkdir /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed/rrna_assess/rrna_removed

cd /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed/rrna_assess/
find . -name "*non_rRNA*" -type f -exec mv {} /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed/rrna_assess/rrna_removed  \;

# navigate to new working dir
cd /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed/rrna_assess/rrna_removed

# adjust names for script
for f in *_non_rRNA_fwd.fq.gz; do
    mv "$f" "${f/_non_rRNA_fwd.fq.gz/_non_rRNA_R1.fq.gz}"
done
for f in *_non_rRNA_rev.fq.gz; do
    mv "$f" "${f/_non_rRNA_rev.fq.gz/_non_rRNA_R2.fq.gz}"
done
```

Your files are now formatted properly for use in downstream steps, such as the pre-normalization or EvidentialGene workflows.