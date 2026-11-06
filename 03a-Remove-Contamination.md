# Identifying & Removing Contamination with Kraken2

[Kraken2](https://github.com/DerrickWood/kraken2) is a taxonomic classification system that uses k-mers to assign sequences or reads to a taxonomic group of origin. You can use it to classify reads before assembly, for example to check what proportion of reads come from a symbiont or from contamination.

The most up-to-date kraken-related scripts are located at `/n/data1/hms/cellbio/allard/lab/pipelines/kraken`.

## Running Kraken2

`run_kraken.slurm` submits itself as a SLURM array job with **one job per sample per confidence level**. When all jobs finish, it automatically runs `summarize_kraken.slurm` (if it is in the same directory as `run_kraken.slurm`) to produce a summary table.

### Step 1: Make a sample_list.txt

Create a text file listing the unique sample ID for each sample, one per line. The script expects both forward and reverse reads for each sample.

Each sample ID is matched **as a substring** of the FASTQ file names, using `_R1_` / `_R2_` (or `_R1.` / `_R2.`, see below) to tell forward from reverse. **Exactly one R1 file and one R2 file must match each sample ID.** If more than one file matches, that sample's jobs fail with an error listing the matches. This happens, for example, if `S1` and `S10` both exist (so `S1` also matches `S10`), or if you have separate lane files for one sample. Use more specific sample IDs, or merge or rename the files.

For example, if my files look like this:
```less
Es001pB-UDI04_R1_001_val_1.fq.gz  Es002pB-UDI08_R1_001_val_1.fq.gz
Es001pB-UDI04_R2_001_val_2.fq.gz  Es002pB-UDI08_R2_001_val_2.fq.gz
```

then my `sample_list.txt` will look like this:
```less
Es001pB-UDI04
Es002pB-UDI08
```

Blank lines, lines starting with `#`, duplicate entries, and Windows line endings are ignored.

**Where the script looks for the sample list:** if you don't pass `-s`, it uses `./sample_list.txt` (the directory you run `sbatch` from). If that doesn't exist, it uses `<FASTQ_DIR>/sample_list.txt`.

### Step 2: Run

```bash
# navigate to fastq directory
cd /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed

# make a list of all your unique samples
ls *fq.gz | sed -E 's/_(R1|R2).*//' | sort -u > sample_list.txt

# check the sample list - make sure it looks correct
cat sample_list.txt

# run kraken (defaults: 3 confidence levels, 4 threads, 64G memory per job)
sbatch /n/data1/hms/cellbio/allard/lab/pipelines/kraken/run_kraken.slurm -f .
```

Example with all common options specified:
```bash
sbatch /n/data1/hms/cellbio/allard/lab/pipelines/kraken/run_kraken.slurm \
  -f /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata \
  -s /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/sample_list.txt \
  -d /n/data1/hms/cellbio/allard/lab/databases/kraken/elysia_kraken_db \
  -c 0.8,0.99 \
  -o /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/kraken_out \
  -w /n/scratch/users/${USER:0:1}/${USER} \
  -t 8 \
  -m 96G \
  -T 0-12:00 \
  -A allard_coa431
```

### Options

```less
Usage: sbatch run_kraken.slurm [options]

Options:
  -f  DIR      Directory containing FASTQ files       (default: current directory)
  -s  FILE     File listing sample names, one per line
                                                       (default: ./sample_list.txt,
                                                        then <FASTQ_DIR>/sample_list.txt)
  -d  DIR      Path to Kraken2 database               (default: Allard Lab Elysia database)
  -c  LIST     Comma-separated confidence thresholds, 0.0-1.0
                                                       (default: 0.75,0.90,0.95)
                                                       e.g. -c 0.9  or  -c 0.8,0.99
  -o  DIR      Output directory for final results     (default: <FASTQ_DIR>/kraken_out)
  -t  N        Threads per array job                  (default: 4)
  -m  MEM      Memory per array job                   (default: 64G)
  -w  DIR      Scratch/working directory for intermediate files
                                                       (default: /n/scratch/users/<first letter>/<user>)
  -A, --account    SLURM account                      (default: allard_coa431)
  -p, --partition  Partition for the array jobs       (default: short)
  -T, --time       Time limit per array job           (default: 0-06:00)
  --no-email   Suppress the completion email
  -h, --help   Show usage (run with `bash run_kraken.slurm -h`, not sbatch)
```

Long options accept either `--account myaccount` or `--account=myaccount`. The same applies to `--work-dir`, `--partition`, and `--time`.

**Default database.** Unless you pass `-d`, the script uses the Elysia database at `/n/data1/hms/cellbio/allard/lab/databases/kraken/elysia_kraken_db`, which contains the following k-mer databases:
- Viruses
- Archaea
- Bacteria
- Deuterostomia
- Fungi
- Viridiplantae

This should be appropriate for most use cases.

**Confidence thresholds.** Each threshold becomes its own output folder named by percent, so `0.75` goes to `conf_75/` and `0.9` goes to `conf_90/`. Use whole-percent values. Two values that map to the same folder (e.g. `0.9` and `0.90`) are rejected.

**Scratch directory (`-w`).** Kraken2 writes its output to scratch during each job. On success the results are copied to the output directory. Scratch files are preserved after the run and auto-deleted after 30 days. Your `/n/scratch` space must already exist. If the script reports that it cannot create the work directory, set up your scratch space first (see the O2 scratch documentation), or pass a different directory with `-w`.

**Memory, threads, and time.** Kraken2 loads the whole database into memory, so `-m` must be larger than the database size. If jobs die with out-of-memory errors, increase `-m`. If jobs hit the time limit, increase `-T` (formats like `0-12:00` or `12:00:00` both work). If you pick a different partition with `-p`, make sure `-T` fits within that partition's limit.

**Accounts.** The script runs a small coordinator job first, which then submits the array jobs and the summary job.
- By default everything is submitted under `allard_coa431`.
- If you belong to a different account, pass it to `sbatch` *before* the script name so the coordinator job also uses it: `sbatch -A myaccount run_kraken.slurm -f . ...`. That account is then used automatically for the array and summary jobs.
- Passing `-A myaccount` *after* the script name changes the account for the array and summary jobs only. The coordinator still runs under `allard_coa431`.

**Email.** A completion email is sent automatically (by the summary job) if you have a `~/.forward` file set. Use `--no-email` to turn it off.

### FASTQ file detection

```less
Files are matched using the pattern: *${SAMPLE}*_R1_* and *${SAMPLE}*_R2_*
Anything before, after, or between the sample name and the R1/R2 tag is allowed.
Also handles names ending in _R1.fq.gz / _R1.fastq.gz (no trailing underscore,
e.g. BBNorm output).
Supported extensions: .fq  .fastq  .fq.gz  .fastq.gz
R1 and R2 must both be compressed or both uncompressed.
```

## Output

Everything is written to the output directory (`<FASTQ_DIR>/kraken_out` by default):

```less
kraken_out/
├── conf_75/
│   ├── <sample>_report.txt        # Kraken2 report (taxon summary)
│   └── <sample>_output.txt        # per-read classifications
├── conf_90/
├── conf_95/
├── logs/
│   ├── kraken2_coordinator_<timestamp>_<jobid>.log   # submission log
│   ├── kraken2_<timestamp>_<arrayjob>_<task>.log     # one per sample/confidence
│   ├── kraken2_<timestamp>_<arrayjob>_<task>.err
│   └── kraken_summary_<timestamp>.log
├── task_list_<timestamp>.txt      # which array task = which sample/confidence
├── kraken_summary_<timestamp>.txt # summary (if summarize_kraken.slurm was found)
└── kraken_summary_<timestamp>.tsv
```

**Reruns:** if both the report and output files already exist for a sample and confidence level, that job is skipped. To rerun one, delete its `_report.txt` and `_output.txt`. This also means you can resubmit the same command to pick up only the samples that failed.

## Troubleshooting

- **Nothing happened or the job disappeared:** look for `run_kraken_ERROR_<jobid>.log` in the directory you submitted from. Setup errors (bad directory, missing sample list, bad database path, invalid options) are printed there and in your terminal.
- **Submission worked, but a sample failed:** check `kraken_out/logs/` for that sample's `.log` and `.err` files. Use `squeue -u $USER` to monitor running jobs and `sacct -j <arrayjobid>` to see how finished jobs ended.
- **"Multiple R1/R2 files match":** your sample ID matches more than one file. Make the ID more specific, or merge or rename the files.
- **"No R1/R2 FASTQ file found":** check the sample ID against the actual file names, and check that `-f` points to the right directory. The files must be directly in that directory, not in subfolders.
- **Out of memory or time limit:** increase `-m` or `-T` and resubmit. Completed samples are skipped.
- **Invalid account/partition error at submission:** check the `-A` and `-p` values you used.

## Filtering Reads

`filter_kraken.slurm` removes reads that Kraken2 assigned to unwanted taxonomic groups and writes cleaned, paired FASTQ files. Like `run_kraken.slurm`, it submits itself as a SLURM array job with **one job per sample**. A summary job then runs after all samples finish.

Run it on the results of **one confidence level at a time**, for example `kraken_out/conf_90`. Kraken2 must have been run first.

### Example

```bash
# Filter the 90% confidence results using the default exclusion list
sbatch /n/data1/hms/cellbio/allard/lab/pipelines/kraken/filter_kraken.slurm \
  -c /path/to/kraken_out/conf_90 \
  -f /path/to/fastqs
```

Example with all common options specified:
```bash
sbatch /n/data1/hms/cellbio/allard/lab/pipelines/kraken/filter_kraken.slurm \
  -c /path/to/kraken_out/conf_90 \
  -f /path/to/fastqs \
  -o /path/to/kraken_out/filtered_conf_90 \
  -w /n/scratch/users/${USER:0:1}/${USER} \
  -x 10239,2157,2,33511,4751,33090 \
  -m 32G \
  -T 0-08:00 \
  -A allard_coa431
```

### Options

```less
Usage: sbatch filter_kraken.slurm -c conf_dir -f fastq_dir [options]

Options:
  -c  DIR      Kraken2 results for ONE confidence level, e.g. kraken_out/conf_90   (required)
  -f  DIR      Directory containing the FASTQ files                                (required)
  -o  DIR      Output directory
                                   (default: <parent of -c>/filtered_<name of -c>,
                                    e.g. kraken_out/filtered_conf_90)
  -w  DIR      Scratch/working directory
                                   (default: /n/scratch/users/<first letter>/<user>)
  -x  LIST     Comma-separated taxids to exclude
                                   (default: 10239,2157,2,33511,4751,33090)
  -m  MEM      Memory per array job                (default: 24G)
  -A, --account    SLURM account                   (default: allard_coa431)
  -p, --partition  Partition for the array jobs    (default: short)
  -T, --time       Time limit per array job        (default: 0-04:00)
  --no-email   Suppress the completion email
  -h, --help   Show usage (run with `bash filter_kraken.slurm -h`, not sbatch)
```

The account, scratch, and email options behave exactly as described for `run_kraken.slurm`. Pass `-A` to `sbatch` *before* the script name if you are not in `allard_coa431`.

### What gets removed

By default, reads classified as any of these groups **or anything beneath them** are removed:

| Taxid | Group |
|---|---|
| 10239 | Viruses |
| 2157 | Archaea |
| 2 | Bacteria |
| 33511 | Deuterostomia |
| 4751 | Fungi |
| 33090 | Viridiplantae |

These are the same groups that make up the default Elysia database. In practice, filtering with the defaults removes essentially every read Kraken2 could classify and keeps the rest. That means **unclassified reads, plus any reads Kraken2 assigned to a node above these groups** (for example the root or "cellular organisms"). Reads are only removed if they fall *within* an excluded group, not above it.

To remove different groups, give your own taxids with `-x`. You can find taxids in the 5th column of any `*_report.txt` file, or in the NCBI Taxonomy browser. Taxids that are not in the report are reported in the log. This is how you would catch a typo.

**Choosing a confidence level.** Higher confidence thresholds make Kraken2 classify fewer reads. Fewer reads are then removed, and more are kept as unclassified. Lower thresholds remove more reads but are more likely to remove reads that were misclassified. Compare the retained counts across levels before deciding.

### Input requirements

- `-c` must contain, for each sample, both `<sample>_report.txt` and `<sample>_output.txt`. Samples with only a report are skipped with a warning in the coordinator log.
- `-f` must contain exactly one R1 and one R2 file for each sample, using the same name matching rules as `run_kraken.slurm`. Paired reads are required, because Kraken2 was run with `--paired`.
- Use the **same FASTQ files** that were given to Kraken2. The read IDs in the Kraken2 output have to match.

### Output

```less
filtered_conf_90/
├── <sample>_filtered_R1.fastq.gz
├── <sample>_filtered_R2.fastq.gz
├── filter_summary_<timestamp>.txt    # per-sample retained counts
├── filter_summary_<timestamp>.tsv    # same, as a table
└── logs/
    ├── filter_coordinator_<timestamp>_<jobid>.log
    ├── filter_<timestamp>_<arrayjob>_<task>.log   # one per sample
    ├── filter_<timestamp>_<arrayjob>_<task>.err
    ├── filter_summary_<timestamp>_<jobid>.log
    └── sample_list_<timestamp>.txt
```

Each sample's log shows the original classification, how many read pairs are in each excluded group, how many pairs were expected to be retained based on the report, and how many were actually written. If those two numbers differ, the log prints a note. This usually means the report, output, and FASTQ files are not from the same Kraken2 run.

**Reruns:** a sample is skipped if both of its filtered files already exist. To redo a sample, delete its `_filtered_R1.fastq.gz` and `_filtered_R2.fastq.gz`. You can also resubmit the same command to run only the samples that failed. If you change `-x` and want to redo everything, use a new `-o` directory.

### Troubleshooting

- **Nothing happened or the job disappeared:** look for `filter_kraken_ERROR_<jobid>.log` in the directory you submitted from.
- **"No sample with both \*_report.txt and \*_output.txt":** `-c` should point to a single confidence folder such as `kraken_out/conf_90`, not to `kraken_out`.
- **"Multiple R1/R2 files match" / "No R1/R2 FASTQ file found":** see the FASTQ detection rules in the Kraken2 section above.
- **Out of memory or time limit:** increase `-m` or `-T` and resubmit. Completed samples are skipped.
- **Sample marked FAILED in the summary:** check that sample's `.log` and `.err` in `logs/`.