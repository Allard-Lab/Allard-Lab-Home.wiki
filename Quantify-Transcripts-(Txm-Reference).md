> [[←|02 Trim Adapters & QC]] If you haven't trimmed your reads yet, you may need to [[go back a step|02 Trim Adapters & QC]]. If you don't yet have the `transcriptomes` conda env, see [[01 Transcriptomics Setup]].
>
> If you have a genome and annotation, see [[01 Map Reads to Genome Reference]]. To check alignment-based mapping rates against a *de novo* transcriptome, see [[<<Map to Transcriptome (STAR) page>>]].

## Quantify Reads with kallisto
In this step, you will quantify your trimmed paired-end reads against a transcriptome FASTA (for example, from Trinity) with kallisto. The script does the whole job in one command:

1. Builds the kallisto index from your transcriptome FASTA (skipped if a valid index already exists)
2. Quantifies every sample in your input directory (one SLURM array task per sample)
3. Summarizes pseudoalignment rates and emails you when it finishes

> [!NOTE]
> This step produces **transcript-level abundance estimates** (`abundance.tsv` / `abundance.h5`) that you can import into R with tximport for DESeq2. kallisto does not produce BAM files. If you want alignments or STAR-style mapping diagnostics, see [[<<Map to Transcriptome (STAR) page>>]].

> [!WARNING]
> kallisto's pseudoalignment can show **lower mapping rates than Salmon** on fragmented or non-model *de novo* assemblies. If your rates look low, run [[<<Salmon page>>]] on the same reads and compare before drawing conclusions. See [[#Interpreting the pseudoalignment rate]].

The pipeline script referenced here will process all the files in an input directory. For bare-bones commands you can run yourself, see [[<<Manual Workflow (Mapping)>>]].

> [!WARNING]
> Run with `bash`, not `sbatch`
> `run_kallisto.sh` is a launcher. Run it with `bash` on a login node. It submits its own SLURM jobs.

## Before You Start
You will need:
- **Trimmed paired-end reads** in one directory (see [[02 Trim Adapters & QC]]). Subdirectories are ignored.
- **A transcriptome FASTA** (plain or `.gz`) with **unique transcript names**. kallisto uses the header up to the first space as the transcript ID, and the script stops with an error if it finds a duplicate.
- **Write access** to the folder containing the FASTA, because the index is saved there by default. If you can't write there, use `-x` to choose another location.
- **Your library's strandedness** (see [[#Strandedness]]).

### Supported read file names
R1/R2 pairs are auto-detected. Supported naming conventions (also `.fq.gz`):
- `*_R1_001.fastq.gz` / `*_R2_001.fastq.gz` (standard Illumina)
- `*_R1.fastq.gz` / `*_R2.fastq.gz`
- `*_1.fastq.gz` / `*_2.fastq.gz`
- `*_R1_*_val_1.fq.gz` / `*_R2_*_val_2.fq.gz` (TrimGalore output)

The sample name is the R1 file name with the R1 suffix removed. Each sample's results go in `<sample>_kallisto/`.

## Script Usage
```less
Usage: bash run_kallisto.sh -f fastq_dir -o output_dir (-r transcriptome.fa | -x kallisto.idx) [options]

Required:
  -f  Paired-end FASTQ directory
  -o  Output directory

Reference (provide the FASTA to build an index OR an existing index):
  -r  Transcriptome FASTA (.gz ok). Builds the index if no valid one exists.
      Saved next to the FASTA as <fasta_name>.kallisto.idx (reused next time).
  -x  kallisto index FILE (.idx). Reused if valid; if it does not exist and -r
      is given, the index is built there.

Optional:
  -b  Bootstrap samples                             (default: 100; 0 to skip)
  --strand STR           Library strandedness: none, rf, fr   (default: none)
                         rf = --rf-stranded (first read reverse, dUTP/Illumina stranded kits)
                         fr = --fr-stranded (first read forward)
  -t  Threads per quant job                         (default: 8)
  -m  Memory per quant job                          (default: auto from index size)
  -p  SLURM partition for quantification            (default: auto; highmem if > 250 GB)
  --index-mem STR        Memory for index build     (default: auto from FASTA size)
  --index-time STR       Time limit for index build (default: 02:00:00; 08:00:00 if > 500 Mb)
  --index-partition STR  Partition for index build  (default: auto)
  --dry-run              Show what would be submitted, then exit
  --no-email             Suppress email notification
              Default: email sent automatically if ~/.forward is set
```

## First Run: Build the Index and Quantify
Preview the plan first. `--dry-run` prints the memory, partition, strandedness, and index location the script chose, and submits nothing:
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/mapping_reads/run_kallisto.sh \
    -f /path/to/trimmed_reads \
    -o /path/to/kallisto_output \
    -r /path/to/transcriptome.fasta \
    --strand rf \
    --dry-run
```
Check the **Index**, **Build**, **Strandedness**, **Memory/task**, and **Partition** lines. If they look right, run the same command again without `--dry-run`.

### Example
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/mapping_reads/run_kallisto.sh \
    -f /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/00_fastq/trimmed \
    -o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/03_kallisto \
    -r /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/<<assembly>>/Trinity.fasta \
    --strand rf
```
Three jobs are submitted: the index build, the quantification array (which waits for the index), and a summary job.

> [!important] Where the index is saved, and reusing it
> The index is a single file saved **next to your transcriptome FASTA** as `<fasta_name>.kallisto.idx`. For the example above, that is `.../Trinity.kallisto.idx`.
>
> **You only need to build the index once per transcriptome.** The script prints the index location when it submits the build. For every later run on the same transcriptome, either:
> - run the same command again (the existing index is detected and reused), or
> - point to the index directly with `-x`, as shown below.
>
> Build logs are in a `logs/` folder next to the index.

## Later Runs: Reuse an Existing Index
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/mapping_reads/run_kallisto.sh \
    -f /path/to/trimmed_reads \
    -o /path/to/new_kallisto_output \
    -x /path/to/transcriptome.kallisto.idx \
    --strand rf
```

> [!tip] Re-running after failures
> Samples that already have a finished `<sample>_kallisto/abundance.tsv` are skipped. If some samples fail, run the same command again and only the missing ones are processed. A sample appears under its final name only when kallisto has finished it, so a killed job never leaves a half-finished result behind.

> [!warning] Don't launch the same command twice while the index is still building
> The script only detects a *finished* index, so a second launch would submit a second build. Wait for the index job to finish (`squeue -u $USER`) before re-running.

## Strandedness
kallisto does not detect strandedness for you. The wrong setting will quietly lose or misassign counts, so check before you run.

| `--strand` | Meaning | Typical library |
|---|---|---|
| `none` (default) | Unstranded | Unstranded kits |
| `rf` | `--rf-stranded`, first read reverse | dUTP / Illumina stranded kits (very common) |
| `fr` | `--fr-stranded`, first read forward | Less common |

If you don't know your library type, check with the Salmon `-l A` automatic setting, which reports the inferred type in `lib_format_counts.json`. If you also have a genome, the `ReadsPerGene` column check on the [[01 Map Reads to Genome Reference]] page gives the same answer.

## Bootstraps
`-b` sets the number of bootstrap samples (default **100**). They estimate quantification uncertainty and are needed for sleuth. They are **not** needed for tximport + DESeq2. Use `-b 0` to skip them, which makes the run faster and the output files smaller.

## Automatic Resource Sizing
The script reads your FASTA, counts bases, and works out the following:

| Quantity | How it is estimated |
|---|---|
| Index build memory | bases × ~30 bytes × 2 safety + 2 GB (minimum 16G), 1 CPU |
| Index build time | 2 h, or 8 h for transcriptomes over 500 Mb |
| Quantification memory | 2 × index file size + 8 GB (minimum 16G). Measured if the index exists, estimated from the FASTA if not |
| Partition | `highmem` if the estimate is over **250 GB**, otherwise `short` |

- On `highmem`, jobs are limited to **20 CPUs**. A higher `-t` is reduced automatically, and the script tells you.
- Quantification jobs have a 12 h limit.
- Override any of these with `-m`, `-p`, `--index-mem`, `--index-time`, or `--index-partition`. The banner shows what was chosen and whether it was automatic.

> [!note] These are estimates
> They are rules of thumb that have not been calibrated on large assemblies. After a real run, compare actual use with what was requested:
> ```bash
> sacct -j <index_jobid> --format=JobID,State,Elapsed,MaxRSS,ReqMem
> seff <array_jobid>_1
> ```
> The script prints the first command when it submits a build. If a job runs out of memory or requests far too much, tell the pipeline maintainer.

## Outputs
Per sample, in `<output_dir>/<sample>_kallisto/`:

| File | Description |
|---|---|
| `abundance.tsv` | Plain-text estimates: `target_id`, `length`, `eff_length`, `est_counts`, `tpm` |
| `abundance.h5` | The same estimates plus bootstraps (HDF5) |
| `run_info.json` | Run summary, including `n_processed` and `n_pseudoaligned` |

Also in the output directory: `logs/` with the launcher, array, index, and summary logs.

### Monitoring
```bash
squeue -u $USER                                   # job status
tail -f /path/to/kallisto_output/logs/run_kallisto_*.log
cat /path/to/kallisto_output/logs/kallisto_summary_*.out   # after it finishes
```
If `~/.forward` is set, you get an email when the index is built and when quantification finishes (or fails). Use `--no-email` to turn this off.

## Using the Output in DESeq2
Import the per-sample results with tximport. You need a **transcript-to-gene map** (`tx2gene`) with two columns, transcript ID and gene ID. If your assembly came from Trinity, it provides one: `Trinity.fasta.gene_trans_map` (gene first, transcript second, so swap the columns). See [[<<tx2gene page>>]].

```r
library(tximport)
samples <- c("sampleA", "sampleB", "sampleC")
files <- file.path("03_kallisto", paste0(samples, "_kallisto"), "abundance.h5")
names(files) <- samples

txi <- tximport(files, type = "kallisto", tx2gene = tx2gene)
# then: DESeqDataSetFromTximport(txi, colData = coldata, design = ~ condition)
```
`abundance.h5` needs the `rhdf5` package. If you'd rather not install it, point `files` at `abundance.tsv` instead; tximport reads both.

## Interpreting the pseudoalignment rate
The summary reports `pseudoalign_rate`, the fraction of reads kallisto could assign to at least one transcript.

- **Low rates (for example below ~50%)** are common with fragmented or non-model assemblies. kallisto needs long exact k-mer matches (k = 31), so indels, truncated transcripts, and divergence all lower the rate.
- **Reads can have nowhere to map.** If your samples contain material from another organism that isn't in the reference, such as algal food or symbionts in an animal sample, those reads will not align. Adding those transcriptomes to the reference can raise the rate.
- **Compare with Salmon** on the same reads before deciding the assembly is the problem. Salmon's selective alignment is generally more tolerant.
- **Compare rates across samples.** One sample far below the rest usually points to a sample-prep problem or contamination.

## Troubleshooting
| Message / symptom | Fix |
|---|---|
| `Provide a reference` | Give `-r` (to build) or `-x` (existing index). |
| `No usable kallisto index at ...` | The index doesn't exist yet. Add `-r transcriptome.fa` to build it. |
| `-x must be a kallisto index FILE` | kallisto's index is a single `.idx` file, not a directory. |
| `Duplicate transcript name in ...` | Transcript IDs must be unique (up to the first space). Rename or deduplicate the headers. |
| `Cannot create the index in ... (not writable)` | You can't write next to the FASTA. Use `-x /your/path/name.kallisto.idx`. |
| Index job `OUT_OF_MEMORY` in `sacct` | Rerun with a larger `--index-mem`. |
| Array job `CANCELLED` right after the index job fails | Expected. The quantification is cancelled when the index build fails. Read the build log in the `logs/` folder next to the index. |
| Quantification task `OUT_OF_MEMORY` | Rerun with a larger `-m`. Finished samples are skipped. |
| Very low pseudoalignment rate | See [[#Interpreting the pseudoalignment rate]]. Check `--strand` and compare with Salmon. |
| `*_kallisto.tmp` folders left in the output | A task was killed mid-run. They are ignored and cleaned up when you re-run. |