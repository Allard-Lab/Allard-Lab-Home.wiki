# Detecting and Removing rRNA from Sequencing Reads
> [[← | 02 Trim Adapters & QC]] Make sure you have already trimmed the adapters off your reads. If you have not, [[go back a step | 02 Trim Adapters & QC]].
> 
> [[→ | 03c Normalize Reads]] If you have already removed rRNA from your reads, you can proceed to the [[next step | 03c Normalize Reads]]. 

## Install SortMeRNA
The script is written for **SortMeRNA 7.0.0**. Older versions (e.g. 4.3.x) may crash or use different flags and output naming, so make sure your environment has exactly 7.0.0.

```bash
# return to base (deactivates any active conda environment)
conda activate

# if you already have an env named sortmerna, check its version first:
#   conda list -n sortmerna sortmerna
# if it is not 7.0.0, delete it and start fresh:
conda env remove -n sortmerna

# create a new env with SortMeRNA 7.0.0
conda create -n sortmerna --override-channels -c conda-forge -c bioconda sortmerna=7.0.0 python=3.12

# verify the install
conda activate sortmerna
sortmerna --version     # should report: SortMeRNA version 7.0.0

# return to base
conda activate
```

If the install fails with a message like `pin on python =3.6`, a Python version is pinned in your conda config. Look for it and remove the pin, then rerun the `conda create` command:
```bash
conda config --show pinned_packages
cat ~/.condarc
```

### Test the install (optional, recommended)
Run the script on the lab's small test reads before running real data. This takes a few minutes.
```bash
TD=/n/data1/hms/cellbio/allard/lab/utils/testing_scripts
OUT=/n/scratch/users/${USER:0:1}/${USER}/rrna_script_test
S=/n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/rrna/rrna_quantify.sh

bash $S -1 $TD/test_R1.fq.gz -2 $TD/test_R2.fq.gz -s test_pe -o $OUT
```
When the job finishes (`squeue -u $USER`), check that the log reports `SortMeRNA: 7.0.0` and ends with `All done`, and that the summary file exists:
```bash
cat $OUT/logs/test_pe_rrna_*.err
cat $OUT/test_pe_rrna_quant/test_pe_rrna_summary.txt
```

## Run the Assessment Script
The `rrna_quantify.sh` script takes individual fastq files or an input directory with multiple files in it. It quantifies the rRNA fraction in RNA-seq reads using SortMeRNA and writes new fastq files for each sample: one with all identified rRNA reads and one with the rRNA reads removed. It also creates a `*rrna_summary.txt` file for each sample that reports how much rRNA was detected. Each sample is submitted as its own SLURM job. Paired-end and single-end samples can be mixed in one directory.

### Usage
You do not need to provide a sample_list with the directory because this script runs on every sample separately.

```less
Usage: bash rrna_quantify.sh [-1 r1.fq.gz] [-s sample] [-o outdir] [options]
       bash rrna_quantify.sh [-i input_dir] [-o outdir] [options]

Options:
  -1, --reads1      Forward/single-end reads (FASTQ or FASTQ.gz)    (required, single mode)
  -2, --reads2      Reverse reads                                    (optional; omit for single-end)
  -s, --sample      Sample name / output file prefix                 (required, single mode)
  -i, --input-dir   Directory of reads for batch mode                (required, batch mode)
  -o, --outdir      Output directory                                 (required)
  -e, --conda-env   Conda environment                                (default: sortmerna)
  -d, --db          Database FASTA or directory of *.fasta files     (default: Allard lab smr_v4.3)
  -a, --account     Slurm account to charge                          (default: allard_coa431)
  -h, --help        Print full help and exit

FASTQ file detection (batch mode):
  Every *.fastq.gz / *.fq.gz / *.fastq / *.fq in the directory (non-recursive)
  is considered. Files are paired when a mate is found:
    TrimGalore output : *_val_1.fq.gz   / *_val_2.fq.gz
    Standard paired   : *_R1_*.fq.gz    / *_R2_*.fq.gz
    BBNorm output     : *_R1.fastq.gz   / *_R2.fastq.gz
    BBNorm left/right : *_left.norm.fq  / *_right.norm.fq
    Numeric style     : *_1.fastq.gz    / *_2.fastq.gz
  Everything else is run as SINGLE-END (including R1/R2-style files whose
  mate is missing; a warning is printed).
  Sample names: read tag and extension are stripped. Two files that resolve
  to the same sample name abort the run.

Restart behavior:
  Resubmit the same command — prior run state is detected automatically.
    Merged outputs exist       → skip to counting only
    Complete chunks            → merge only (no re-alignment)
    Incomplete/no chunks       → remove partial chunks, SortMeRNA resumes from kvdb

Outputs (per sample) — written to <outdir>/<sample>_rrna_quant/
  <sample>_rrna_summary.txt          Human-readable report
  <sample>_sortmerna.log             Full SortMeRNA log
  Paired-end:
    <sample>_rRNA_fwd/rev.fq.gz        rRNA reads
    <sample>_non_rRNA_fwd/rev.fq.gz    Non-rRNA reads
  Single-end:
    <sample>_rRNA.fq.gz                rRNA reads
    <sample>_non_rRNA.fq.gz            Non-rRNA reads
  Shared index cache → <outdir>/sortmerna_idx_cache/
  SLURM logs         → <outdir>/logs/
```

If you are not a member of the Allard lab SLURM account, pass your own with `-a`.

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
This sample had almost 28% rRNA reads (that's 23M reads of the total 84M for that sample!). High rRNA fraction is actually a "worst case" input for most RNA de novo assemblers. Trinity is particularly sensitive because of how it builds and partitions the de Bruijn graph. With very high depth, even a small per-base error rate generates an enormous number of erroneous k-mers. In a de Bruijn graph this shows up as many spurious tips/bubbles/branches around the true rRNA path. Trinity must store, count, traverse, clean, and evaluate these erroneous k-mers, which translates to huge RAM requirements and long runtimes. 

It's best to proceed by removing any rRNA in your reads before attempting a de novo assembly. If you are leery about removing these reads entirely, you can evaluate them (WIP) to convince yourself they are rRNA, or you can even assemble them separately (WIP) and add them back into your assembly. 

### Troubleshooting
Check the per-sample logs in `<outdir>/logs/` (`*_rrna_<jobid>.err` and `.out`).

| Symptom | Likely cause / what to do |
|---|---|
| Job fails with exit 1 right after `Activating conda environment`, with no error message | Usually SortMeRNA itself failed to run. Activate the env and run `sortmerna --version`. It should report 7.0.0. If it errors, or reports an older version, reinstall the env as described above. |
| `SortMeRNA: unknown`, `--out2 : false` and `--idx-dir : false` in the log | The script could not get output from `sortmerna -h`. Same fix as above: make sure `sortmerna --version` and `sortmerna -h` work in the env. |
| `Illegal instruction (core dumped)` / exit 132 | The SortMeRNA binary crashed. Check the installed version (must be 7.0.0). If the version is right, resubmit, since it may be specific to the node the job landed on, and report the node (`sacct -j <jobid> -X -o JobID,NodeList%20,State,ExitCode`). |
| Install fails with `pin on python =3.6` | A Python pin in your conda config. See the install section above. |

## Using rRNA-free reads
Output from the rrna_quantify.sh:
```less
Es001pB-UDI04_non_rRNA_fwd.fq.gz  Es002pB-UDI08_non_rRNA_fwd.fq.gz
Es001pB-UDI04_non_rRNA_rev.fq.gz  Es002pB-UDI08_non_rRNA_rev.fq.gz
Es001pB-UDI04_rRNA_fwd.fq.gz      Es002pB-UDI08_rRNA_fwd.fq.gz
Es001pB-UDI04_rRNA_rev.fq.gz      Es002pB-UDI08_rRNA_rev.fq.gz
```

You just need to save the non_rRNA files to a new working directory, which will be used as the input for downstream steps. You will also re-name these files so that the naming convention matches the expectation of downstream scripts. The rename below is for paired-end data. Single-end output (`*_non_rRNA.fq.gz`) has no fwd/rev suffix.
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