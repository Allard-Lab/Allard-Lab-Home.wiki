# Pre-Normalization with BBNorm and Trinity

This step normalizes all replicates of each sample together using two programs: `BBNorm` and `Trinity` (this is the same in-silico normalization that Trinity runs by default when you use it for assembly).

Normalization reduces the redundancy of very highly expressed transcripts. Reads are kept or discarded based on the median kmer coverage they fall into, so that deeply covered regions are downsampled to approximately a **maximum** target coverage. Reads from low-coverage regions are kept.

By default, Trinity normalizes to a target of 200x, which is quite conservative.

## Running the pre-normalization scripts
These scripts normalize pooled paired-end RNA-seq reads. They are located at:
`/n/data1/hms/cellbio/allard/lab/pipelines/normalization`

### Making the Sample List
Create a list of sample patterns so the script knows which files to pool. For example, if my input reads look like this (three replicates of two samples):
```
Ec1MS1_filtered_R1.fastq.gz  EcWF1_filtered_R1.fastq.gz
Ec1MS1_filtered_R2.fastq.gz  EcWF1_filtered_R2.fastq.gz
Ec1MS2_filtered_R1.fastq.gz  EcWF2_filtered_R1.fastq.gz
Ec1MS2_filtered_R2.fastq.gz  EcWF2_filtered_R2.fastq.gz
Ec1MS3_filtered_R1.fastq.gz  EcWF3_filtered_R1.fastq.gz
Ec1MS3_filtered_R2.fastq.gz  EcWF3_filtered_R2.fastq.gz
```

then my sample list (`to_norm.txt`) looks like this:
```
Ec1MS
EcWF
```

Save the list somewhere convenient. I usually put it in the `cleaned_reads` directory. The same list works for both BBNorm and Trinity.

> **Patterns are matched as filename prefixes.** `Ec1MS` would also match `Ec1MS10_...`, and `Bp` would match `Bpx_...`. Make sure each pattern only matches the files you want pooled.

### General notes
- Use complete (absolute) paths. You can get the current directory with `pwd`.
- **Slurm account:** jobs are charged to `allard_coa431` by default. See each script below for how to change it.
- `-w` should be a scratch directory, usually `/n/scratch/users/${USER:0:1}/${USER}`. Intermediate files are kept there for 30 days and then auto-deleted.

---

### Trinity Normalization
`trinity_normalize.sh` uses Trinity's `insilico_read_normalization.pl` via the Singularity container on O2. It pools replicates from the same sample and normalizes them together.

Trinity normalization is slow, so this is a plain **bash** script that submits a separate Slurm job for every sample.

```less
Usage: bash trinity_normalize.sh -f input_dir -s patterns_file -c coverage \
                                 -o output_dir -w work_dir [-a account] [--no-email]

Options:
  -f  Directory containing paired-end FASTQ files             (required)
  -s  File listing sample patterns, one per line              (required)
  -c  Target normalization coverage depth (e.g. 50 or 100)    (required)
  -o  Output directory for final results (created if absent)  (required)
  -w  Scratch/working directory for intermediate files        (required)
      Recommended: /n/scratch/users/${USER:0:1}/${USER}
  -a  Slurm account to charge all jobs to   (default: allard_coa431)
  --no-email  Suppress the summary email
              (default: one email is sent when all jobs finish, if ~/.forward is set)

Patterns file format:
  (same as BBNorm)

FASTQ file detection:
  (same as BBNorm)

Restart behavior:
  Already-completed patterns are skipped automatically.
  A pattern is complete when both output files exist:
    <output_dir>/<PATTERN>_trinity<COVERAGE>_left.norm.fq
    <output_dir>/<PATTERN>_trinity<COVERAGE>_right.norm.fq
  Resubmit the same command to re-run any patterns that failed or timed out.
  Unfinished patterns restart from the beginning (they do not resume mid-run).

Output structure (example: pattern=Bp, coverage=100):
  <output_dir>/
  ├── Bp_trinity100_left.norm.fq        ← copied from scratch on success
  ├── Bp_trinity100_right.norm.fq
  └── logs/
      ├── tnorm_Bp_<TIMESTAMP>_<jobid>.log    ← SLURM job stdout
      ├── tnorm_Bp_<TIMESTAMP>_<jobid>.err    ← SLURM job stderr
      ├── Bp_trinity100.log                   ← Trinity tool output
      └── tnorm_summary_<TIMESTAMP>_<jobid>.log  ← final summary job

  <work_dir>/tnorm_Bp_<jobid>/                 ← auto-deleted after 30 days
  └── Bp_trinity100_working/                   ← Trinity's working files

Jobs:
  One worker job per pattern, plus one small summary job that runs after all
  workers finish (success or failure) and sends a single email.

Resources per worker job:
  --cpus-per-task=6  --mem=100G  --time=12:00:00  --partition=short
```

---

### BBNorm Normalization
`bbnorm.slurm` uses `bbnorm.sh` from BBTools (via Singularity). It pools replicates from the same sample and normalizes them together. BBNorm is fast enough that all samples run one after another inside a **single job**, so you submit the script directly with `sbatch`.

```less
Usage: sbatch [--account=ACCOUNT] [--mem=XG] bbnorm.slurm \
              -f input_dir -s patterns_file -c coverage -o output_dir -w work_dir [--no-email]

  Dry run (run with bash, NOT sbatch; -w not needed):
       bash bbnorm.slurm -f input_dir -s patterns_file -c coverage -o output_dir --dry-run

Options:
  -f  Directory containing paired-end FASTQ files             (required)
  -s  File listing sample patterns, one per line              (required)
  -c  Target normalization coverage depth (e.g. 50 or 100)    (required)
  -o  Output directory for final results (created if absent)  (required)
  -w  Scratch/working directory for intermediate files        (required)
  --dry-run   Print actions without executing; use with bash, not sbatch
  --no-email  Suppress the email notification
              (default: an email is sent if ~/.forward is set)

Slurm options (go BEFORE bbnorm.slurm):
  --account=ACCOUNT   Account to charge   (default: allard_coa431)
  --mem=XG            Memory              (default: 100G)
  Anything after bbnorm.slurm is passed to the script, not to sbatch.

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

  <work_dir>/bbnorm_<TIMESTAMP>_<jobid>/    ← intermediate files; auto-deleted after 30 days

Resources (defaults):
  --cpus-per-task=16  --mem=100G  --time=12:00:00  --partition=short
  The Java heap is set to 85% of the Slurm memory allocation.
  If a job is OOM-killed (exit 137), resubmit with more memory:
    sbatch --mem=150G /n/data1/hms/cellbio/allard/lab/pipelines/normalization/bbnorm.slurm -f ...
```

> **Note:** with `sbatch`, errors that occur before the log file is created (e.g., a mistyped option or path) are not shown. If a job disappears immediately with no log, run the same command with `bash ... --dry-run` to see the error.

---

## Example

```bash
# go to the directory with your input reads
cd /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/kraken_out/cleaned_reads

# make an output directory
mkdir -p normalized

PIPE=/n/data1/hms/cellbio/allard/lab/pipelines/normalization
READS=/n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/kraken_out/cleaned_reads

# (optional) test file discovery first. Note: bash, not sbatch
bash ${PIPE}/bbnorm.slurm \
    -f ${READS} \
    -s ${READS}/to_norm.txt \
    -c 100 \
    -o ${READS}/normalized/bbnorm100 \
    --dry-run

# ----------------------------------------------------------------------
# BBNorm (uses account allard_coa431 unless you add --account=...)
sbatch ${PIPE}/bbnorm.slurm \
    -f ${READS} \
    -s ${READS}/to_norm.txt \
    -c 100 \
    -o ${READS}/normalized/bbnorm100 \
    -w /n/scratch/users/${USER:0:1}/${USER}

# BBNorm with a different account
sbatch --account=other_account ${PIPE}/bbnorm.slurm \
    -f ${READS} \
    -s ${READS}/to_norm.txt \
    -c 100 \
    -o ${READS}/normalized/bbnorm100 \
    -w /n/scratch/users/${USER:0:1}/${USER}

# ----------------------------------------------------------------------
# Trinity (note: bash, not sbatch)
bash ${PIPE}/trinity_normalize.sh \
    -f ${READS} \
    -s ${READS}/to_norm.txt \
    -c 100 \
    -o ${READS}/normalized/trinity_norm100 \
    -w /n/scratch/users/${USER:0:1}/${USER}

# Trinity with a different account
bash ${PIPE}/trinity_normalize.sh \
    -f ${READS} \
    -s ${READS}/to_norm.txt \
    -c 100 \
    -o ${READS}/normalized/trinity_norm100 \
    -w /n/scratch/users/${USER:0:1}/${USER} \
    -a other_account
```