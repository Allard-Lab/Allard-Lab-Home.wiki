# Pre-Normalization for the Rescue Assembly Workflow

> [←](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/03b%20Remove%20rRNA.md) If your library was prepped using rRNA depletion and you have *not* checked the rRNA content [go back a step](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/03b%20Remove%20rRNA.md). If you already performed **optional** cleaning and rRNA removal steps, <u>you are in the right place</u>. 
> 
> [→](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/rescue_assembly/04%20EvidentialGene%20for%20Rescue%20Assembly.md) If you have pre-normalized your reads, you can proceed to the [next step](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/rescue_assembly/04%20EvidentialGene%20for%20Rescue%20Assembly.md). 

This step performs normalization on all replicates of each sample together using two programs: `BBNorm` and `Trinity` (Trinity's normalization is the same in-silico normalization that Trinity runs when you use it on default settings).

When I am performing the rescue assembly workflow, I typically use both programs to normalize at two depths: 30x and 100x. This is because 30x will give me a reasonable and manageable assembly while 100x will capture some rare transcripts that were lost at 30x. You can adjust as you desire, and you do not necessarily have to do both depths with both programs. See the Rescue Assembly Workflow page to see which steps and inputs can be omitted. 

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

then my sample list (`to_norm.txt`) looks like this:
```
Ec1MS
EcWF
```

Save your sample list somewhere, I usually save it in the `cleaned_reads` directory. The same list works for both programs.

> **Patterns are matched as filename prefixes.** `Ec1MS` would also match `Ec1MS10_...`, and `Bp` would match `Bpx_...`. Make sure each pattern only matches the files you want pooled.

### Usage & Options
I suggest creating a `normalized` directory inside whatever working directory you are using and then saving each normalization into its own directory, e.g. `normalized/bbnorm100`, `normalized/bbnorm30` etc...

- Use complete working directories. You can copy these from terminal by using the command `pwd` to see the current working directory. 
- **The output directory (`-o`) must be different from the input directory (`-f`).**
- `-w` is a scratch directory for intermediate files, usually `/n/scratch/users/${USER:0:1}/${USER}`. Files there are kept for 30 days and then auto-deleted, so final results are copied to `-o`.
- **Slurm account:** jobs are charged to `allard_coa431` by default. See each program below for how to change it.
- **Email:** if `~/.forward` is set, you get an email when the run finishes or fails. Add `--no-email` to suppress it.

#### Trinity Normalization
The `trinity_normalize.sh` script uses Trinity's insilico_read_normalization.pl via the Singularity container on O2. This script pools replicates from the same sample and normalizes them all together. 

Because Trinity's normalization takes a long time to run, this script is run with **`bash`** (not `sbatch`) and schedules a separate job for every sample, plus one small summary job that runs after all of them finish.

```less
Usage: bash trinity_normalize.sh -f input_dir -s patterns_file -c coverage \
                                 -o output_dir -w work_dir [-a account] [--no-email]

Options:
  -f  Directory containing paired-end FASTQ files             (required)
  -s  File listing sample patterns, one per line              (required)
  -c  Target normalization coverage depth (e.g. 50 or 100)    (required)
  -o  Output directory (created if absent)                    (required)
  -w  Working directory for intermediate files (usually scratch)  (required)
  -a  Slurm account to charge jobs to          (default: allard_coa431)
  --no-email  Suppress the summary email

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
  Resubmit the same command to re-run any patterns that failed or timed out.
  Unfinished patterns start over from the beginning (they do not resume).

Output structure (example: pattern=Bp, coverage=100):
  <output_dir>/
  ├── Bp_trinity100_left.norm.fq      (uncompressed)
  ├── Bp_trinity100_right.norm.fq
  └── logs/
      ├── tnorm_Bp_<TIMESTAMP>_<jobid>.log       ← SLURM job stdout
      ├── tnorm_Bp_<TIMESTAMP>_<jobid>.err       ← SLURM job stderr (errors usually here)
      ├── Bp_trinity100.log                      ← Trinity tool output
      └── tnorm_summary_<TIMESTAMP>_<jobid>.log  ← final summary job

  <work_dir>/tnorm_Bp_<jobid>/                   ← auto-deleted after 30 days
  └── Bp_trinity100_working/                     ← Trinity's working files

Resources per worker job:
  --cpus-per-task=6  --mem=100G  --time=12:00:00  --partition=short
  (the time limit applies to each sample)
```

#### BBNorm Normalization
The `bbnorm.slurm` script uses the BBNorm script from BBTools to perform read normalization. This script pools replicates from the same sample and normalizes them all together. Unlike `trinity_normalize.sh`, BBNorm is fast enough to run all samples **one after another inside a single job**, so it is submitted directly with `sbatch` rather than run as a bash script. Because the samples share one job, the 12-hour time limit covers all of them together.

```less
Usage: sbatch [--account=ACCOUNT] [--mem=XG] bbnorm.slurm \
              -f input_dir -s patterns_file -c coverage -o output_dir -w work_dir [--no-email]

  Dry run (use bash, NOT sbatch; -w not needed):
       bash bbnorm.slurm -f input_dir -s patterns_file -c coverage -o output_dir --dry-run

IMPORTANT: sbatch options (--account, --mem, ...) go BEFORE bbnorm.slurm.
           Everything after bbnorm.slurm is passed to the script.

Options:
  -f  Directory containing paired-end FASTQ files             (required)
  -s  File listing sample patterns, one per line              (required)
  -c  Target normalization coverage depth (e.g. 50 or 100)    (required)
  -o  Output directory (created if absent)                    (required)
  -w  Working directory for intermediate files (usually scratch)  (required)
  --dry-run   Print actions without executing (run with bash)
  --no-email  Suppress the email notification

Slurm options (before bbnorm.slurm):
  --account=ACCOUNT   Account to charge   (default: allard_coa431)
  --mem=XG            Memory              (default: 100G)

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

  <work_dir>/bbnorm_<TIMESTAMP>_<jobid>/   ← auto-deleted after 30 days

Resources (defaults):
  --cpus-per-task=16  --mem=100G  --time=12:00:00  --partition=short
  The Java heap is set to 85% of the Slurm memory allocation.
  If a job is OOM-killed (exit 137), resubmit with more memory, e.g.:
    sbatch --mem=150G /n/data1/hms/cellbio/allard/lab/pipelines/normalization/bbnorm.slurm -f ...
```

> **If a BBNorm job disappears immediately with no log:** look for `bbnorm_early_<jobid>.log` in the directory you submitted from. It contains the error (for example, an option placed after the script name). If it isn't there, run the same command with `bash ... --dry-run` to see the error.

#### Example:
```bash
# go to your working directory (usually the directory with the input reads)
cd /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/kraken_out/cleaned_reads

# make a directory for your normalized output
mkdir -p normalized

# shortcuts to keep the commands readable
PIPE=/n/data1/hms/cellbio/allard/lab/pipelines/normalization
READS=$(pwd)

# (optional) check that your files are found, BEFORE submitting. Note: bash, not sbatch
bash ${PIPE}/bbnorm.slurm -f ${READS} -s ${READS}/to_norm.txt -c 100 \
    -o ${READS}/normalized/bbnorm100 --dry-run

# ----------------------------------------------------------------------
# BBNorm (sbatch; uses account allard_coa431 unless you add --account=... BEFORE the script)
sbatch ${PIPE}/bbnorm.slurm \
-f ${READS} \
-s ${READS}/to_norm.txt \
-c 100 \
-o ${READS}/normalized/bbnorm100 \
-w /n/scratch/users/${USER:0:1}/${USER}

sbatch ${PIPE}/bbnorm.slurm \
-f ${READS} \
-s ${READS}/to_norm.txt \
-c 30 \
-o ${READS}/normalized/bbnorm30 \
-w /n/scratch/users/${USER:0:1}/${USER}

# ----------------------------------------------------------------------
# Trinity (bash, not sbatch; add -a ACCOUNT to change the account)
bash ${PIPE}/trinity_normalize.sh \
-f ${READS} \
-s ${READS}/to_norm.txt \
-c 100 \
-o ${READS}/normalized/trinity_norm100 \
-w /n/scratch/users/${USER:0:1}/${USER}

bash ${PIPE}/trinity_normalize.sh \
-f ${READS} \
-s ${READS}/to_norm.txt \
-c 30 \
-o ${READS}/normalized/trinity_norm30 \
-w /n/scratch/users/${USER:0:1}/${USER}
```