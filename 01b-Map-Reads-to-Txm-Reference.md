> [[←|02 Trim Adapters & QC]] If you haven't trimmed your reads yet, you may need to [[go back a step|02 Trim Adapters & QC]]. If you don't yet have the `transcriptomes` conda env, see [[01 Transcriptomics Setup]].
>
> → Looking for gene-level counts for DESeq2? Use [[<<kallisto quantification page>>]], not this page. If you have a genome and annotation, see [[01 Map Reads to Genome Reference]].

## Map Reads to a *de novo* Transcriptome
In this step, you will map your trimmed paired-end reads to a transcriptome FASTA (for example, from Trinity) with STAR. The script does the whole job in one command:

1. Builds the STAR index from your transcriptome FASTA (skipped if a valid index already exists)
2. Maps every sample in your input directory (one SLURM array task per sample)
3. Summarizes mapping rates and emails you when it finishes

> [!WARNING] 
> This is for **diagnostics**, _not quantification_
> Use this to check **mapping rates** and **multi-mapping**, or to compare references. It does **not** produce gene counts (no `--quantMode GeneCounts`, since that needs a genome GTF). For counts to use in DESeq2, use [[<<kallisto quantification page>>]].

The pipeline script referenced here will process all the files in an input directory. For bare-bones commands you can run yourself, see [[<<Manual Workflow (Mapping)>>]].

## Why this is different from mapping to a genome
Transcriptome indices behave differently from genome indices, and the script accounts for it:

- **Every transcript is its own contig.** A Trinity assembly can have hundreds of thousands of contigs. STAR pads each contig, so memory use is much larger than the sequence length suggests. The script sets `genomeChrBinNbits` from the average transcript length to keep this under control.
- **No splicing.** Transcripts are already spliced, so the script sets `--alignIntronMax 1`.
- **Relaxed filters.** Transcriptome references are often fragmented or cross-species, so the script uses looser settings than the genome mode (see the table below).
- **Big indices.** Memory is estimated from your transcriptome, and anything over 250 GB is sent to the `highmem` partition automatically.

| Setting | This script | STAR default |
|---|---|---|
| `--alignIntronMax` | 1 | 0 (determined by genome bins) |
| `--outFilterMatchNminOverLread` | 0.4 | 0.66 |
| `--outFilterScoreMinOverLread` | 0.4 | 0.66 |
| `--outFilterMultimapNmax` | 50 | 10 |
| `--winAnchorMultimapNmax` | 100 | 50 |
| `--seedSearchStartLmax` | 30 | 50 |

> [!WARNING] 
> Don't compare mapping rates across genome and transcriptome modes
> A read counts as mapped here at 40% aligned, versus 66% in the genome mode, so the percentages are not directly comparable. Compare transcriptome vs. transcriptome, or genome vs. genome.

## Before You Start
You will need:
- **Trimmed paired-end reads** in one directory (see [[<<Trimming page>>]]). Subdirectories are ignored.
- **A transcriptome FASTA**, **uncompressed**, with **unique contig names**. STAR uses the name up to the first space, and the script stops with an error if it finds a duplicate.
- **Write access** to the folder containing the FASTA, because the index is saved there by default. If you can't write there, use `-x` to choose another location.

### Supported read file names
R1/R2 pairs are auto-detected. Supported naming conventions (also `.fq.gz`):
- `*_R1_001.fastq.gz` / `*_R2_001.fastq.gz` (standard Illumina)
- `*_R1.fastq.gz` / `*_R2.fastq.gz`
- `*_1.fastq.gz` / `*_2.fastq.gz`
- `*_R1_*_val_1.fq.gz` / `*_R2_*_val_2.fq.gz` (TrimGalore output)

The sample name is the R1 file name with the R1 suffix removed. All outputs are named `<sample>_*`.

## Script Usage
```less
Usage: bash run_star_txm.sh -f fastq_dir -o output_dir (-r transcriptome.fa | -x star_index_dir) [options]

Required:
  -f  Paired-end FASTQ directory
  -o  Output directory

Reference (provide the FASTA to build an index OR an existing index):
  -r  Transcriptome FASTA (uncompressed). Builds the index if no valid one
      exists. Saved next to the FASTA as <fasta_name>_STAR_index (reused next time).
  -x  STAR index directory. Reused if valid; if it does not exist and -r is
      given, the index is built there.

Optional:
  -t  Threads per alignment job                     (default: 16)
  -m  Memory per alignment job                      (default: auto from index size)
  -p  SLURM partition for alignment                 (default: auto; highmem if > 250 GB)
  --index-threads N      Threads for index build    (default: 12; 20 on highmem)
  --index-mem STR        Memory for index build     (default: auto from FASTA size)
  --index-time STR       Time limit for index build (default: 04:00:00; 08:00:00 on highmem)
  --index-partition STR  Partition for index build  (default: auto)
  --dry-run              Show what would be submitted, then exit
  --no-email             Suppress email notification
              Default: email sent automatically if ~/.forward is set
```

## First Run: Build the Index and Map
Preview the plan first. `--dry-run` prints the memory, CPUs, partition, and index location the script chose, and submits nothing:
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/mapping_reads/run_star_txm.sh \
    -f /path/to/trimmed_reads \
    -o /path/to/star_txm_output \
    -r /path/to/transcriptome.fasta \
    --dry-run
```
Check the **Index**, **Build**, **Memory/task**, and **Partition** lines. If they look reasonable, run the same command again without `--dry-run`.

### Example
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/mapping_reads/run_star_txm.sh \
    -f /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/00_fastq/trimmed \
    -o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/02_star_txm \
    -r /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/<<assembly>>/Trinity.fasta
```
Three jobs are submitted: the index build, the alignment array (which waits for the index), and a summary job.

> [!important] Where the index is saved, and reusing it
> The index is saved **next to your transcriptome FASTA** as `<fasta_name>_STAR_index/`. For the example above, that is `.../Trinity_STAR_index/`.
>
> **You only need to build the index once per transcriptome.** The script prints the index location when it submits the build. For every later run on the same transcriptome, either:
> - run the same command again (the existing index is detected and reused), or
> - point to the index directly with `-x`, as shown below.

## Later Runs: Reuse an Existing Index
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/mapping_reads/run_star_txm.sh \
    -f /path/to/trimmed_reads \
    -o /path/to/new_star_txm_output \
    -x /path/to/transcriptome_STAR_index
```

> [!tip] Re-running after failures
> Samples whose BAM already exists in the output directory are skipped. If some samples fail, run the same command again and only the missing ones are processed.

> [!warning] Don't launch the same command twice while the index is still building
> The script only detects a *finished* index, so a second launch would submit a second build into the same directory. Wait for the index job to finish (`squeue -u $USER`) before re-running.

## Automatic Resource Sizing
The script reads your FASTA, counts bases and contigs, and works out the following:

| Quantity | How it is estimated |
|---|---|
| `genomeChrBinNbits` | `min(18, log2(max(average contig length, 150)))` |
| Padded index length | bases + contigs × 2^binbits / 2 |
| Index build memory | padded length × 10 bytes × 1.5 safety + 2 GB (minimum 16G) |
| Alignment memory | 1.5 × index size + 8 GB (minimum 16G). Measured if the index exists, estimated from the FASTA if not |
| Partition | `highmem` if the estimate is over **250 GB**, otherwise `short` |

- On `highmem`, jobs are limited to **20 CPUs**. Higher `-t` or `--index-threads` values are reduced automatically, and the script tells you.
- Build jobs get 12 CPUs and 4 h on `short`, or 20 CPUs and 8 h on `highmem`. Alignment jobs have an 8 h limit.
- STAR's `limitGenomeGenerateRAM` is set to 85% of the build job's memory. If the memory is too small, STAR stops within a minute and prints the minimum it needs, so you can rerun with `--index-mem`.
- Override any of these with `-m`, `-p`, `--index-mem`, `--index-threads`, `--index-time`, or `--index-partition`. The banner shows what was chosen and whether it was automatic.

> [!note] These are estimates
> They are based on STAR's rule of thumb of about 10 bytes of RAM per padded base. After a large build, compare actual use with what was requested:
> ```bash
> sacct -j <index_jobid> --format=JobID,State,Elapsed,MaxRSS,ReqMem
> ```
> The script prints this command when it submits a build. If a job runs out of memory or requests far too much, tell the pipeline maintainer.

## Outputs
Per sample, in the output directory:

| File | Description |
|---|---|
| `<sample>_Aligned.sortedByCoord.out.bam` (+ `.bai`) | Alignments to the transcriptome (each transcript is a "chromosome") |
| `<sample>_Log.final.out` | Mapping statistics (**Uniquely mapped reads %**, **% of reads mapped to multiple loci**) |
| `logs/` | Launcher, array, index, and summary logs |

There is no `ReadsPerGene` file. A `<sample>_SJ.out.tab` file is also written, but it isn't meaningful here because splicing is disabled.

The index build writes its own log to `<index_dir>/logs/`. A successful build ends with `Index OK`.

### Per-transcript hit counts
To get a quick count of reads per transcript from a BAM:
```bash
samtools idxstats sample_Aligned.sortedByCoord.out.bam > sample_idxstats.txt
```
Columns are: transcript name, length, mapped reads, unmapped reads. These are raw alignment counts with multi-mappers included, so use them for diagnostics only.

### Monitoring
```bash
squeue -u $USER                                  # job status
tail -f /path/to/star_txm_output/logs/run_star_txm_*.log
cat /path/to/star_txm_output/logs/star_summary_*.out   # after it finishes
```
If `~/.forward` is set, you get an email when the index is built and when mapping finishes (or fails). Use `--no-email` to turn this off.

## Interpreting Mapping Rates
- A high **multi-mapping** percentage is normal for *de novo* assemblies. Trinity reports many isoforms of the same gene, so reads match several contigs.
- Because the filters are relaxed, a high overall mapping rate does not on its own mean the assembly is good. Look at unique and multi-mapped percentages together.
- To compare assemblies or references, run each one the same way and compare results across the same samples.

> [!note] Disk space
> Sorted BAMs are large. If you only need mapping statistics, keep the `*_Log.final.out` files and delete the BAMs. Run large jobs from scratch space.

## Troubleshooting
| Message / symptom | Fix |
|---|---|
| `Provide a reference` | Give `-r` (to build) or `-x` (existing index). |
| `No usable STAR index at ...` | The index doesn't exist yet. Add `-r transcriptome.fa` to build it. |
| `Duplicate contig name in ...` | STAR needs unique names (up to the first space). Rename or deduplicate the headers. |
| `STAR needs an uncompressed FASTA` | `gunzip` the FASTA first. |
| `Cannot create the index in ... (not writable)` | You can't write next to the FASTA. Use `-x /your/path/STAR_index`. |
| Index job fails and says `limitGenomeGenerateRAM` is too small | Rerun with `--index-mem` at or above the value STAR prints. |
| Index job `OUT_OF_MEMORY` in `sacct` | Rerun with a larger `--index-mem`. Above 250G, the script switches to `highmem`. |
| Array job `CANCELLED` right after the index job fails | Expected. The alignment is cancelled when the index build fails. Read `<index_dir>/logs/*.log`. |
| Alignment task `OUT_OF_MEMORY` | Rerun with a larger `-m`. Finished samples are skipped. |
| Alignment job pending for a long time on `highmem` | `highmem` is a shared, limited partition. Check `squeue -u $USER -o "%i %j %T %r"` for the reason. |