# Pre-Normalization with BBNorm and Trinity
This step performs normalization on all replicates of each sample together using two programs: `BBNorm` and `Trinity` (this is the same in-silico normalization that Trinity normally runs when you use it on default settings).

By default, Trinity runs its normalization algorithm at 200x. This means that it will try to reduce all the kmers in the dataset to a **maximum** of 200x coverage and discard the rest. This is quite a conservative setting

## Running the pre-normalization scripts
These scripts normalize pooled paired-end RNA-seq reads. They are located at: `/n/data1/hms/cellbio/allard/lab/pipelines/normalization`.

### Making the Sample List
You will need to create a list of samples that will help the script figure out which files to pool. For example, if my input reads look like this (three replicates of two samples):
```
Ec1MS1_filtered_R1.fastq.gz  EcWF1_filtered_R1.fastq.gz
Ec1MS1_filtered_R2.fastq.gz  EcWF1_filtered_R2.fastq.gz
Ec1MS2_filtered_R1.fastq.gz  EcWF2_filtered_R1.fastq.gz
Ec1MS2_filtered_R2.fastq.gz  EcWF2_filtered_R2.fastq.gz
Ec1MS3_filtered_R1.fastq.gz  EcWF3_filtered_R1.fastq.gz
Ec1MS3_filtered_R2.fastq.gz  EcWF3_filtered_R2.fastq.gz
```

Then my sample list (to_norm.txt) looks like this:
```
Ec1MS
EcWF
```

Save your sample list somewhere, I usually save it in the `cleaned_reads` directory. 

### Usage & Options
Use complete working directories. You can copy these from terminal by using the command `pwd` to see the current working directory. 

#### Trinity Normalization
The `trinity_normalize.sh` script uses Trinity's insilico_read_normalization.pl via the Singularity container on O2. This script pools replicates from the same sample and normalizes them all together. 

Because trinity's normalization takes a long time to run, this script schedules separate jobs for every sample. 

```less
Usage: bash trinity_normalize.sh -f input_dir -s patterns_file -c coverage -o output_dir

Options:
  -f  Directory containing paired-end FASTQ files             (required)
  -s  File listing sample patterns, one per line              (required)
  -c  Target normalization coverage depth (e.g. 50 or 100)    (required)
  -o  Output directory (created if absent)                    (required)
  -w  Working directory (usually scratch)                     (required)

Patterns file format:
  One pattern per line. Blank lines and lines starting with # are ignored.
  All FASTQ files whose names start with a pattern are pooled together.
  Example:
    Bp
    Sp
    Mp

FASTQ file detection:
  Files whose names start with <PATTERN> are matched.
  R1/R2 pairs are auto-detected. Supported naming conventions:
    *_R1.fastq.gz        / *_R2.fastq.gz
    *_R1_001.fastq.gz    / *_R2_001.fastq.gz
    *_val_1.fq.gz        / *_val_2.fq.gz    (TrimGalore output)
    *_1.fastq.gz         / *_2.fastq.gz
    (same patterns with .fq.gz extension)

Restart behavior:
  Already-completed patterns are skipped automatically.
  A pattern is complete when both output files exist:
    <output_dir>/<PATTERN>_trinity<COVERAGE>_left.norm.fq
    <output_dir>/<PATTERN>_trinity<COVERAGE>_right.norm.fq
  Resubmit the same command to resume after a timeout or failure.

Output structure (example: pattern=Bp, coverage=100):
  <output_dir>/
  ├── Bp_trinity100_left.norm.fq
  ├── Bp_trinity100_right.norm.fq
  ├── Bp_trinity100_working/
  └── logs/
      ├── tnorm_Bp_<TIMESTAMP>_<jobid>.log    ← SLURM job stdout
      ├── tnorm_Bp_<TIMESTAMP>_<jobid>.err    ← SLURM job stderr
      └── Bp_trinity100.log                   ← Trinity tool output

Resources per worker job:
  --cpus-per-task=6  --mem=100G  --time=12:00:00  --partition=short
```

#### BBNorm Normalization
The `bbnorm.slurm` script uses the BBNorm script from BBTools to perform read normalization. This script pools replicates from the same sample and normalizes them all together. Unlike the `trinity_normalize.sh` script, BBNorm is fast enough to run sequentially on the short partition, so it is submitted directly with `sbatch` rather than running a bash script. 

```less

Usage: sbatch bbnorm.slurm -f input_dir -s patterns_file -c coverage -o output_dir

Options:
  -f  Directory containing paired-end FASTQ files             (required)
  -s  File listing sample patterns, one per line              (required)
  -c  Target normalization coverage depth (e.g. 50 or 100)    (required)
  -o  Output directory (created if absent)                    (required)
  -w  Working directory (usually scratch)                     (required)
  --dry-run  Print actions without executing (no SLURM resources needed)

Patterns file format:
  One pattern per line. Each pattern is matched as a filename prefix.
  All FASTQ files whose names start with a pattern are pooled together.
  Blank lines and lines starting with # are ignored.
  Example:
    Bp
    Sp

FASTQ file detection:
  Files whose names start with <PATTERN> are matched.
  R1/R2 pairs are auto-detected. Supported naming conventions:
    *_R1.fastq.gz        / *_R2.fastq.gz
    *_R1_001.fastq.gz    / *_R2_001.fastq.gz
    *_val_1.fq.gz        / *_val_2.fq.gz    (TrimGalore output)
    *_1.fastq.gz         / *_2.fastq.gz
    (same patterns with .fq.gz extension)

Output structure (example: pattern=Bp, coverage=100):
  <output_dir>/
  ├── Bp_bbnorm100_R1.fastq.gz
  ├── Bp_bbnorm100_R2.fastq.gz
  ├── Bp_bbnorm100_kmer_hist_before.txt
  ├── Bp_bbnorm100_kmer_hist_after.txt
  └── logs/
      ├── bbnorm_<TIMESTAMP>_<jobid>.log   ← full job log
      └── Bp_bbnorm100.log                 ← BBNorm tool output

Resources:
  --cpus-per-task=20  --mem=250G  --time=12:00:00  --partition=short
  Override on command line: sbatch --mem=400G bbnorm.slurm -f ...
```

#### Example:
```bash
# navigate to working dir (usually dir with input reads)
/n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/kraken_out/cleaned_reads

# make a normalization dir for your output
mkdir normalization

# BBNorm
sbatch /n/data1/hms/cellbio/allard/lab/pipelines/normalization/bbnorm.slurm \
-f /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/kraken_out/cleaned_reads \
-s /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/kraken_out/cleaned_reads/to_norm.txt \
-c 100 \
-o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/kraken_out/cleaned_reads/normalized/bbnorm100
-w /n/scratch/users/${USER:0:1}/${USER}

# ----------------------------------------------------------------------
# Trinity
bash /n/data1/hms/cellbio/allard/lab/pipelines/normalization/trinity_normalize.sh \
-f /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/kraken_out/cleaned_reads \
-s /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/kraken_out/cleaned_reads/trinity_to_norm.txt \
-c 100 \
-o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/kraken_out/cleaned_reads/normalized/trinity_norm100
-w /n/scratch/users/${USER:0:1}/${USER}
```