> [[←|02 Trim Adapters & QC]] If you haven't trimmed your reads yet, you may need to [[go back a step|02 Trim Adapters & QC]].
>
> → Once your reads are mapped, proceed to [[differential expression analysis|02 Differential Expression with DESeq]].

## Map Reads to a Genome
In this step, you will map your trimmed paired-end reads to a reference genome with STAR and get per-gene read counts. The script does the whole job in one command:

1. Builds the STAR index from your genome FASTA and GTF (skipped if a valid index already exists)
2. Maps every sample in your input directory (one SLURM array task per sample)
3. Counts reads per gene across all samples with featureCounts and writes one count matrix
4. Summarizes mapping rates and emails you when it finishes

Memory, CPUs, and time for the index build are chosen automatically from the size of your genome, and alignment memory is chosen from the size of the index. You can override any of them.

The pipeline script referenced here will process all the files in an input directory. For bare-bones commands you can run yourself, see [[Map Reads to Genome (basic scripts)]].

## Before You Start
You will need:
- **Trimmed paired-end reads** in one directory (see [[02 Trim Adapters & QC]]). Subdirectories are ignored.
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
  --no-counts           Do not run featureCounts after mapping
  --fc-opts STR         Extra featureCounts options, quoted, e.g. "-M --fraction"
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

The script prints a summary of what it will do before submitting anything. Check the **Index** and **Memory/task** lines, then let it run. Four jobs are submitted: the index build, the alignment array (which waits for the index), a summary job, and a featureCounts job (which waits for the alignment array). If you reuse an existing index, there is no index job.

When it finishes (or fails), you get an email with the path to the count matrix and the assignment rate for each sample. The counting job only runs if the index was built successfully. If the index build fails, or no samples were mapped, the counting job is cancelled automatically and you get no email from it. The STAR emails tell you what went wrong.

> [!IMPORTANT] 
> Where the index is saved, and reusing it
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

> [!TIP] 
> Re-running after failures
> Samples whose BAM already exists in the output directory are skipped. If some samples fail, run the same command again and only the missing ones are processed.

> [!WARNING] 
> Don't launch the same command twice while the index is still building
> The script only detects a *finished* index, so a second launch would submit a second build into the same directory. Wait for the index job to finish (`squeue -u $USER`) before re-running.

## STAR Script Behaviors

### Automatic Resource Sizing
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

## STAR Outputs
Per sample, in the output directory:

| File | Description |
|---|---|
| `<sample>_Aligned.sortedByCoord.out.bam` (+ `.bai`) | Sorted alignments |
| `<sample>_Log.final.out` | Mapping statistics (check **Uniquely mapped reads %**) |
| `<sample>_ReadsPerGene.out.tab` | Per-gene counts |
| `<sample>_SJ.out.tab` | Splice junctions |
| `logs/` | Launcher, array, index, and summary logs |
| `featureCounts/gene_counts_matrix.tsv` | Gene count matrix for all samples (see [[#Gene Counts (featureCounts)]]) |
| `featureCounts/` | Full featureCounts tables, assignment summaries, and logs |

The index build also writes its own log to `<index_dir>/logs/`. A successful build ends with `Index OK`.

All STAR alignment parameters are defaults. Only output options are set: a coordinate-sorted BAM, unmapped reads kept in the BAM (`--outSAMunmapped Within`), and `--quantMode GeneCounts`.

### Monitoring
```bash
squeue -u $USER                                  # job status
tail -f /path/to/star_output/logs/run_star_genome_*.log
cat /path/to/star_output/logs/star_summary_*.out # after it finishes
```
If `~/.forward` is set, you get an email when the index is built and when mapping finishes (or fails). Use `--no-email` to turn this off.

### Checking Your STAR Results

> [!TIP] 
> Mapping quality
> Open the summary (`star_summary_*.out`) or each `*_Log.final.out`. Uniquely mapped reads below ~70% are worth investigating (wrong reference, contamination, poor annotation). Lower values are expected if you are mapping to a different species.

> [!WARNING] 
> Choose the right count column before running DESeq2 (this is irrelevant if you use featureCounts output instead - see below)
> `ReadsPerGene.out.tab` has four columns: `gene_id | unstranded | read 1 same strand | read 1 reverse strand`. The first four rows are summary rows (`N_unmapped`, etc.). For dUTP/Illumina stranded kits you usually want **column 4**. Check it on a real sample:
> ```bash
> grep -v '^N_' sample_ReadsPerGene.out.tab | awk '{a+=$2; b+=$3; c+=$4} END{print "col2="a, "col3="b, "col4="c}'
> ```
> If col3 ≈ col4, the library is unstranded (use col2). If one is much larger than the other, use that column.

> [!NOTE] 
> Disk space
> Sorted BAMs are large. If you only need mapping statistics, keep the `*_Log.final.out` files and delete the BAMs. Run large jobs from scratch space.

## Gene Counts (featureCounts)
After mapping, the script automatically runs [featureCounts](https://subread.sourceforge.net/) on all of your BAMs and writes one gene-by-sample count matrix. Compared to `ReadsPerGene.out.tab`, you get a single combined file, gene lengths, and a report of how many reads were assigned to genes in each sample.

You don't need to do anything extra. The featureCounts job is queued behind the alignment array and starts when the array finishes. It counts whatever BAMs exist, even if a few samples failed. Skip it with `--no-counts`.

Everything it needs is worked out for you:

| Setting | Where it comes from |
|---|---|
| GTF, feature type, attribute | Read from the STAR index (so `--exon-feature CDS` for BRAKER carries over) |
| Strandedness | Inferred from each sample's `ReadsPerGene.out.tab` |
| Paired vs. single-end | Detected per BAM. Each group is counted separately, then merged into one matrix |

### Counting output
Results are written to `featureCounts/` inside your STAR output directory:

| File | Description |
|---|---|
| `gene_counts_matrix.tsv` | Raw counts. First column `Geneid`, then one column per sample. **Use this for DESeq2.** |
| `counts_paired.txt` / `counts_single.txt` | Full featureCounts output, including gene `Length`. Only the layouts you have are written. |
| `counts_*.txt.summary` | Assigned and unassigned read breakdown per sample |
| `logs/featurecounts_<jobid>.out` | Strand call and assignment rate for each sample |

Check the log once the job finishes:
```bash
cat /path/to/star_output/featureCounts/logs/featurecounts_*.out
head -3 /path/to/star_output/featureCounts/gene_counts_matrix.tsv
```
The log has one `strand <sample>: 0|1|2` line per sample. They should all agree. It also lists the assignment rate (percent of reads counted in a gene) for each sample.

> [!NOTE] 
> Multi-mapping reads
> By default featureCounts counts only uniquely mapping reads and ignores multi-mappers. To count them fractionally, add `--fc-opts "-M --fraction"` to your command. Whichever you choose, use the same setting for every sample in a project.

> [!IMPORTANT] 
> Don't move or delete the GTF after building the index
> The script finds the GTF through the path recorded in the STAR index. If you moved or renamed it, the counting job stops with `GTF not found`. Run `run_featurecounts.sh` yourself with `--gtf` (see below).

> [!TIP] 
> Assignment rate
> Check the assignment rate for each sample in `featureCounts/logs/featurecounts_*.out`. For a good poly-A library, roughly 60 to 90% is typical. Much lower usually means the wrong strand setting, contig names that don't match between the FASTA and GTF, or the wrong feature type (e.g. `exon` vs `CDS`).

### Run featureCounts on a finished STAR run
Use this if you mapped before featureCounts was added, passed `--no-counts`, or want to count again with different settings. There are two ways.

**Option A: re-run your STAR command (simplest).**
Give the same command with the existing index. Every BAM already exists, so nothing is re-mapped and only the counting job is submitted:
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/mapping_reads/run_star_genome.sh \
    -f /path/to/trimmed_reads \
    -o /path/to/star_output \
    -x /path/to/genome_STAR_index
```
You should see `To process: 0 / N`, then `All done.`, then a featureCounts job ID. If `featureCounts/gene_counts_matrix.tsv` already exists, nothing is submitted. Delete that file first to recount.

**Option B: run the counting script directly.**
This gives you control over strandedness, memory, and which BAMs are counted:
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/mapping_reads/run_featurecounts.sh \
    -b /path/to/star_output \
    -o /path/to/star_output/featureCounts \
    --star-index /path/to/genome_STAR_index
```

#### Example
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/mapping_reads/run_featurecounts.sh \
    -b /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/01_star_mapped \
    -o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/01_star_mapped/featureCounts \
    --star-index /n/data1/hms/cellbio/allard/lab/elissa/genomes/eclarki/GCA_033675545.1_ASM3367554v1_genomic_STAR_index
```
The script submits itself as a single job and returns immediately.

#### Script usage
```less
Usage: bash run_featurecounts.sh -b bam_dir -o out_dir (--star-index idx_dir | --gtf GTF) [options]

Required:
  -b  BAM directory
  -o  Output directory
  --star-index DIR   STAR index. The GTF, feature type, and attribute it was built with are used.
  --gtf GTF          Count against this GTF instead (or if the index's GTF has moved).

Optional:
  -s  Strand: auto | 0 | 1 | 2      (default: auto)
        auto = infer from STAR's ReadsPerGene files next to the BAMs
        0 = unstranded, 1 = stranded, 2 = reverse-stranded (dUTP / most Illumina stranded kits)
  -t  Threads                       (default: 8)
  -m  Memory                        (default: 8G)
  -p  SLURM partition               (default: short)
  --time STR          Time limit    (default: 02:00:00)
  --feature STR       Feature type  (default: from the index, else exon; CDS for BRAKER)
  --attribute STR     Grouping attribute (default: from the index, else gene_id)
  --pattern GLOB      BAM file name pattern (default: *_Aligned.sortedByCoord.out.bam)
  --opts STR          Extra featureCounts options, quoted, e.g. "-M --fraction"
  --after JOBID       Start after this job finishes
  --local             Run in your current session instead of submitting a job
                      (use inside an interactive session)
  --no-email          Do not send an email when the job finishes or fails
```

> [!TIP] 
> Counting BAMs from somewhere else
> The script isn't limited to STAR runs from this pipeline. Any coordinate-sorted **genome** BAMs work. Point `-b` at the directory, set `--pattern` to match the file names, give `--gtf`, and set `-s` yourself (automatic strand detection needs STAR's `ReadsPerGene` files).

> [!WARNING] 
> Only for genome alignments
> featureCounts needs reads aligned to a genome. It does not work on BAMs from transcriptome mapping (`run_star_txm.sh`, `run_bowtie2.sh`), or on Salmon and kallisto output, which have no genome coordinates.


## Troubleshooting
| Message / symptom | Fix |
|---|---|
| `Provide a reference` | Give `--genome` and `--gtf`, or `-x` with an existing index. |
| `No usable STAR index at ...` | The index doesn't exist yet. Add `--genome` and `--gtf` to build it. |
| `Index ... has no annotation` | The index was built without a GTF. Rerun with `--genome` and `--gtf` to rebuild it. |
| `STAR needs an uncompressed genome FASTA` | `gunzip` the FASTA or GTF first. |
| `Cannot create the index in ... (not writable)` | You can't write next to the FASTA. Use `-x /your/path/STAR_index`. |
| Index job fails with `exonInfo.tab missing` | The GTF wasn't incorporated. Check that its contig names match the FASTA, and try `--exon-feature CDS` if there are no `exon` lines. |
| Array job and `featureCounts_*` job `CANCELLED` right after the index job fails | Expected. Mapping and counting are cancelled when the index build fails. Read `<index_dir>/logs/*.log`. |
| Alignment task out of memory (`OUT_OF_MEMORY` in `sacct`) | Rerun with a larger `-m`, e.g. `-m 64G`. Finished samples are skipped. |
| `featureCounts: GTF not found` | The GTF recorded in the index has moved. Run `run_featurecounts.sh` with `--gtf /path/to/genomic.gtf`. |
| `-s auto needs STAR *_ReadsPerGene.out.tab files` | The BAMs weren't made with this pipeline. Run `run_featurecounts.sh` directly with `-s 0`, `1`, or `2`. |
| `Samples disagree on strandedness` | Samples were prepared with different kits, or one library is bad. Check the `strand <sample>` lines in the log, then pass `-s` explicitly with `run_featurecounts.sh`. |
| `featureCounts not found` | In the `transcriptomes` environment: `conda install -c bioconda subread`. |
| Very low assignment rate | See the tip under **Checking Your Results**. |
| `Option A` re-run does nothing | `featureCounts/gene_counts_matrix.tsv` already exists. Delete it to recount, or run `run_featurecounts.sh` directly. |
| No email from the counting job | Check that `~/.forward` is set and that you didn't pass `--no-email`. If the job was killed for memory or time, no email is sent, so check `featureCounts/logs/` or `sacct`. |