> [[←|02 Trim Adapters & QC]] If you haven't trimmed your reads yet, you may need to [[go back a step|02 Trim Adapters & QC]].
>
> → Once your reads are mapped, proceed to [[differential expression analysis|02 Differential Expression with DESeq]].

## Map Reads to a Genome
In this step, you will map your trimmed paired-end reads to a reference genome with STAR and get per-gene read counts. The script does the whole job in one command:

1. Builds the STAR index from your genome FASTA and GTF (skipped if a valid index already exists)
2. Maps every sample in your input directory (one SLURM array task per sample)
3. Summarizes mapping rates and emails you when it finishes

Memory, CPUs, and time for the index build are chosen automatically from the size of your genome, and alignment memory is chosen from the size of the index. You can override any of them.

The pipeline script referenced here will process all the files in an input directory. For bare-bones commands you can run yourself, see [[<<Manual Workflow (Mapping)>>]].

> [!warning] Run with `bash`, not `sbatch`
> `run_star_genome.sh` is a launcher. Run it with `bash` on a login node. It submits its own SLURM jobs.

## Before You Start
You will need:
- **Trimmed paired-end reads** in one directory (see [[<<Trimming page>>]]). Subdirectories are ignored.
- **A genome FASTA** (`.fa`, `.fna`). Must be **uncompressed**.
- **A GTF annotation**. Must be **uncompressed**, with `gene_id` and `transcript_id` on the exon lines. The contig names must match the FASTA.
- **Write access** to the folder containing the FASTA, because the index is saved there by default. If you can't write there (e.g. a shared genome folder), use `-x` to choose another location.

### Convert GFF to GTF (if needed)
NCBI downloads usually come as GFF3. If the file header says `##gff-version 3`, convert it:
```bash
conda activate transcriptomes
gffread genomic.gff -T -o genomic.gtf
```

### Supported read file names
R1/R2 pairs are auto-detected. Supported naming conventions (also `.fq.gz`):
- `*_R1_001.fastq.gz` / `*_R2_001.fastq.gz` (standard Illumina)
- `*_R1.fastq.gz` / `*_R2.fastq.gz`
- `*_1.fastq.gz` / `*_2.fastq.gz`
- `*_R1_*_val_1.fq.gz` / `*_R2_*_val_2.fq.gz` (TrimGalore output)

The sample name is the R1 file name with the R1 suffix removed. All outputs are named `<sample>_*`.

## Script Usage
```less
Usage: bash run_star_genome.sh -f fastq_dir -o output_dir (--genome FASTA --gtf GTF | -x star_index_dir) [options]

Required:
  -f  Paired-end FASTQ directory
  -o  Output directory

Reference (provide the files to build an index OR an existing index):
  --genome FASTA   Genome FASTA (uncompressed)  } builds the index if no valid one
  --gtf GTF        GTF annotation               } exists. Saved next to the FASTA as
                                                  <fasta_name>_STAR_index (reused next time)
  -x  STAR index directory, built WITH a GTF. Reused if valid; if it does not
      exist and --genome/--gtf are given, the index is built there.

Optional:
  -t  Threads per alignment job                     (default: 16)
  -m  Memory per alignment job                      (default: auto from index size)
  -p  SLURM partition                               (default: short)
  --read-length N       Read length for index build (default: auto-detect from FASTQs)
  --exon-feature STR    GTF exon feature            (default: exon; CDS for BRAKER)
  --index-threads N     Threads for index build     (default: auto from FASTA size)
  --index-mem STR       Memory for index build      (default: auto from FASTA size)
  --index-time STR      Time limit for index build  (default: auto from FASTA size)
  --index-partition STR Partition for index build   (default: same as -p)
  --index-opts STR      Extra index-build options, quoted, e.g. "-b 12"
  --no-email            Suppress email notification
              Default: email sent automatically if ~/.forward is set
```

## First Run: Build the Index and Map
Give the script your reads, your genome FASTA, and your GTF.
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/mapping_reads/run_star_genome.sh \
    -f /path/to/trimmed_reads \
    -o /path/to/star_output \
    --genome /path/to/genome.fa \
    --gtf /path/to/genomic.gtf
```

### Example
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/mapping_reads/run_star_genome.sh \
    -f /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/00_fastq/trimmed \
    -o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/01_star_mapped \
    --genome /n/data1/hms/cellbio/allard/lab/elissa/genomes/eclarki/GCA_033675545.1_ASM3367554v1_genomic.fna \
    --gtf /n/data1/hms/cellbio/allard/lab/elissa/genomes/eclarki/genomic.gtf
```

The script prints a summary of what it will do before submitting anything. Check the **Index** and **Memory/task** lines, then let it run. Three jobs are submitted: the index build, the alignment array (which waits for the index), and a summary job.

> [!important] Where the index is saved, and reusing it
> The index is saved **next to your genome FASTA** as `<fasta_name>_STAR_index/`. For the example above, that is `.../genomes/eclarki/GCA_033675545.1_ASM3367554v1_genomic_STAR_index/`.
>
> **You only need to build the index once per genome.** The script prints the index location when it submits the build. For every later run on the same genome, either:
> - run the same command again (the existing index is detected and reused), or
> - point to the index directly with `-x`, as shown below.

## Later Runs: Reuse an Existing Index
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/mapping_reads/run_star_genome.sh \
    -f /path/to/trimmed_reads \
    -o /path/to/new_star_output \
    -x /path/to/genome_STAR_index
```
The index must have been built **with a GTF**. If it wasn't, the script stops and tells you to rebuild it with `--genome` and `--gtf`.

> [!tip] Re-running after failures
> Samples whose BAM already exists in the output directory are skipped. If some samples fail, run the same command again and only the missing ones are processed.

> [!warning] Don't launch the same command twice while the index is still building
> The script only detects a *finished* index, so a second launch would submit a second build into the same directory. Wait for the index job to finish (`squeue -u $USER`) before re-running.

## Automatic Resource Sizing
| Genome FASTA size | Index memory | CPUs | Time |
|---|---|---|---|
| < 500 MB | 16G | 8 | 1 h |
| 500 MB to 2 GB | 32G | 12 | 2 h |
| 2 to 4 GB | 64G | 16 | 4 h |
| ≥ 4 GB | ~16 GB per Gb of genome | 16 | 8 h |

- For genomes under 500 MB, `genomeSAindexNbases` is also set automatically from the genome size.
- Alignment memory per sample is set to about 1.5 × the index size + 8 GB (minimum 16G). If the index doesn't exist yet, the size is estimated from the FASTA.
- Alignment jobs have an 8 h time limit.
- Override any of these with `-m`, `--index-mem`, `--index-threads`, `--index-time`, or `--index-partition`. The script prints the values it chose (and whether they were automatic) before submitting.

### Small or fragmented genomes
Pass extra index options in quotes. For example, for a genome with many small scaffolds:
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/mapping_reads/run_star_genome.sh \
    -f /path/to/trimmed_reads -o /path/to/star_output \
    --genome genome.fa --gtf genomic.gtf \
    --index-opts "-b 12"
```
`-s`, `-b`, and `-m` are passed through to STAR as `genomeSAindexNbases`, `genomeChrBinNbits`, and `limitGenomeGenerateRAM`.

### BRAKER annotations
If your GTF has no `exon` lines (BRAKER output usually has `CDS` only), add `--exon-feature CDS`.

## Outputs
Per sample, in the output directory:

| File | Description |
|---|---|
| `<sample>_Aligned.sortedByCoord.out.bam` (+ `.bai`) | Sorted alignments |
| `<sample>_Log.final.out` | Mapping statistics (check **Uniquely mapped reads %**) |
| `<sample>_ReadsPerGene.out.tab` | Per-gene counts |
| `<sample>_SJ.out.tab` | Splice junctions |
| `logs/` | Launcher, array, index, and summary logs |

The index build also writes its own log to `<index_dir>/logs/`. A successful build ends with `Index OK`.

All STAR alignment parameters are defaults. Only output options are set: a coordinate-sorted BAM, unmapped reads kept in the BAM (`--outSAMunmapped Within`), and `--quantMode GeneCounts`.

### Monitoring
```bash
squeue -u $USER                                  # job status
tail -f /path/to/star_output/logs/run_star_genome_*.log
cat /path/to/star_output/logs/star_summary_*.out # after it finishes
```
If `~/.forward` is set, you get an email when the index is built and when mapping finishes (or fails). Use `--no-email` to turn this off.

## Checking Your Results

> [!tip] Mapping quality
> Open the summary (`star_summary_*.out`) or each `*_Log.final.out`. Uniquely mapped reads below ~70% are worth investigating (wrong reference, contamination, poor annotation). Lower values are expected if you are mapping to a different species.

> [!warning] Choose the right count column before running DESeq2
> `ReadsPerGene.out.tab` has four columns: `gene_id | unstranded | read 1 same strand | read 1 reverse strand`. The first four rows are summary rows (`N_unmapped`, etc.). For dUTP/Illumina stranded kits you usually want **column 4**. Check it on a real sample:
> ```bash
> grep -v '^N_' sample_ReadsPerGene.out.tab | awk '{a+=$2; b+=$3; c+=$4} END{print "col2="a, "col3="b, "col4="c}'
> ```
> If col3 ≈ col4, the library is unstranded (use col2). If one is much larger than the other, use that column.

> [!note] Disk space
> Sorted BAMs are large. If you only need mapping statistics, keep the `*_Log.final.out` files and delete the BAMs. Run large jobs from scratch space.

## Troubleshooting
| Message / symptom | Fix |
|---|---|
| `Provide a reference` | Give `--genome` and `--gtf`, or `-x` with an existing index. |
| `No usable STAR index at ...` | The index doesn't exist yet. Add `--genome` and `--gtf` to build it. |
| `Index ... has no annotation` | The index was built without a GTF. Rerun with `--genome` and `--gtf` to rebuild it. |
| `STAR needs an uncompressed genome FASTA` | `gunzip` the FASTA or GTF first. |
| `Cannot create the index in ... (not writable)` | You can't write next to the FASTA. Use `-x /your/path/STAR_index`. |
| Index job fails with `exonInfo.tab missing` | The GTF wasn't incorporated. Check that its contig names match the FASTA, and try `--exon-feature CDS` if there are no `exon` lines. |
| Array job `CANCELLED` right after the index job fails | Expected. The alignment is cancelled when the index build fails. Read `<index_dir>/logs/*.log`. |
| Alignment task out of memory (`OUT_OF_MEMORY` in `sacct`) | Rerun with a larger `-m`, e.g. `-m 64G`. Finished samples are skipped. |