# UTR Annotation Pipeline: How To Use It
This page is the practical guide. For what each stage does and why, see **UTR Annotation Pipeline: How It Works**.

The pipeline is at `/n/data1/hms/cellbio/allard/lab/pipelines/build_reference/annotate_UTRs`.

```less
Usage: bash run_utr_pipeline.sh <config.sh> [options]

Options:
  --start-from N     Submit stages >= N (earlier outputs must already exist)
  --accept-samples   Proceed with an auto-generated sample table after you have reviewed it
  --force            Re-run per-sample array tasks that are already done
  --dry-run          Validate and write run_config.sh, but do not submit anything
  --no-email         Suppress failure e-mails
  --account STR      Slurm account to charge (default: allard_coa431)
```

You only ever edit **your own copy of the config**. The launcher is permanent and no project settings are hard-coded in it.

## General notes
- Use the `transcriptomes` conda environment: `source "$(conda info --base)/etc/profile.d/conda.sh"; conda activate transcriptomes`.
- Use absolute paths everywhere in the config.
- Run `set +H` first if you paste commands containing `!`.
- **Always start with `--dry-run`.** It checks the config and inputs and prints every `sbatch` line, and submits nothing.
- **Do not edit `slurm/` or `scripts/` while any `utr_` job is queued.** Running jobs read those files when they start. Check with:
  `squeue -u $USER -h -o '%j' | grep -c '^utr_'`
- Big per-run folders (`alignments/`, `sc/`) are best symlinked to scratch (`/n/scratch/users/${USER:0:1}/${USER}/...`) **before** the first run. The Elysia run needed about 155 GB and 27 GB. Files on scratch are deleted after about 30 days.

---

## Step 1: Gather your inputs

| Input | Notes |
|---|---|
| Genome FASTA | Uncompressed (`.gz` is refused). The contig names must match your annotation. |
| Annotation | GTF or GFF3. For UTR features it needs CDS records. |
| Sample table (or read folder) | See below. |
| Single-cell read 2 FASTQs | Optional but recommended; gives the 3' evidence |
| Organelle FASTA and GTF | Only if the organelle genome is missing or unannotated |

### The sample table
Tab-separated, with a header. One row per library:

```less
sample_id  assay      layout  strandedness  fastq_1  fastq_2  bam  minimap2_preset
fin-1      short_rna  paired  unstranded    /path/fin-1_R1.fq.gz  /path/fin-1_R2.fq.gz  NA  NA
```

`assay` is `short_rna` or `long_rna`. Strandedness must be given for every library (`unstranded`, `rf`, `fr` for short reads). It **cannot be guessed from file names**.

You can leave `SAMPLES_TSV=""` and set `SHORT_READS_DIR` (and optionally `LONG_READS_DIR`) instead. The launcher then writes `samples.generated.tsv` from the file names, prints it, and stops. Check the pairing and sample IDs, then rerun the **same command with `--accept-samples`**. If you need to change anything, copy the generated table, edit it, and point `SAMPLES_TSV` at the copy.

> **If `SAMPLES_TSV` is set, `SHORT_READS_DIR` and `LONG_READS_DIR` must still be either empty or existing folders.** The launcher checks them even when it does not use them.

### The single-cell table
Tab-separated, **no header**: `library_id<TAB>R2.fastq.gz[,R2b.fastq.gz,...]`. Leave `SC_SAMPLES_TSV=""` to skip the single-cell stages (14, 16, 17). Without them there is no 3' single-cell evidence, and the pipeline relies on bulk evidence alone.

---

## Step 2: Make your config
Copy the template and edit the copy. Keep your config somewhere permanent (for example `elissa/<species>/utr_annot/`) because it is the record of what you ran.

```bash
P=/n/data1/hms/cellbio/allard/lab/pipelines/build_reference/annotate_UTRs
cp $P/utr_config_TEMPLATE.sh /path/to/mygenome_utr_config.sh
```

Every option in the template has a comment. The launcher stops and names any setting that is missing, so an old config that lacks a newer option is easy to fix. These are the ones you will touch most:

| Setting | Meaning / typical value |
|---|---|
| `PROJECT_NAME` | Prefix of the final files. Letters, digits, `_ . -` only. |
| `OUTPUT_DIR` | The run folder. **Use a new one per run.** |
| `SCRATCH_DIR` | `/n/scratch/users/${USER:0:1}/${USER}` |
| `ID_PREFIX` | Namespace for **new** genes and transcripts, e.g. `EcUTR`. Letters and digits, starting with a letter. Must not clash with existing IDs. |
| `GENOME_FASTA`, `ANNOTATION` | Absolute paths |
| `ANNOTATION_FORMAT` | `auto`, `gtf` or `gff3` |
| `GFF3_GENE_ID_ATTR`, `GFF3_TRANSCRIPT_ID_ATTR`, `STRIP_ID_PREFIXES` | Only matter for GFF3, or to strip prefixes such as `gene-` and `rna-` from output IDs. Stage 0 stops if two genes would get the same ID. |
| `SAMPLES_TSV`, `SC_SAMPLES_TSV` | See step 1 |
| `SHORT_STRANDEDNESS`, `LONG_STRANDEDNESS` | Only used when the table is generated |
| `STAR_SJDB_OVERHANG` | Read length minus 1 (149 for 150 bp reads) |
| `EXT_5P_ENABLED` | `yes`/`no`. 5' extension uses bulk evidence only. |
| `EXT_BOUND_RULE`, `EXT_GENE_BUFFER_BP` | `stop_at_gene` and 50 |
| `EXT_CAP_3P_BP`, `EXT_CAP_5P_BP` | 10000 and 0 |
| `EXT_MIN_ASSEMBLIES` | Assemblies that must support an end (2) |
| `SC_MAX_READS`, `SC_THRESHOLD`, `SC_SCAN_MAX_BP`, `SC_DEPTH_GRID` | Single-cell scan. `SC_THRESHOLD` must be one of `SC_DEPTH_GRID`. |
| `EXT_SUSPECT_ACTION`, `EXT_SUSPECT_MIN_BP`, `EXT_SUSPECT_FALLBACK` | Runaway handling (see the How It Works page). Keep `EXT_CAP_3P_BP` at or above `EXT_SUSPECT_MIN_BP`. |
| `NOVEL_MIN_ASSEMBLIES`, `NOVEL_SE_MIN_ASSEMBLIES` | Evidence needed for new genes |
| `CDS_MODE` | `reference` (no CDS for novel models) or `transdecoder` |
| `MAKE_REFERENCES` | `yes` to write `final/references/` |
| `S00_…` to `S19_…` | Partition, time, memory, CPUs for each stage |
| `ORGANELLE_FASTA`, `ORGANELLE_GTF`, `ORGANELLE_CONTIGS` | Organelle options (empty = off) |
| `EXTEND_ONLY_TRANSCRIPTS` | Restricted pass (empty = off) |

> **Thresholds are summed read depths over all libraries at the `SC_MAX_READS` cap.** They are **not** normalised. Changing the cap or the number of libraries changes what a given value means.

**Resources.** O2 `short` allows 12 hours. The launcher refuses requests above 20 CPUs or 250 GB per job, and any `short` request over 12 h. Request what the job needs: the lab prefers small jobs not to over-request. After a run, `scripts/report_resource_usage.py <OUTPUT_DIR>` prints peak memory, CPU efficiency and suggested sizes per stage. Use it to resize your config for the next run. Stages with runtimes of a minute or two give unreliable suggestions.

---

## Step 3: Dry run

```bash
source "$(conda info --base)/etc/profile.d/conda.sh"; conda activate transcriptomes
P=/n/data1/hms/cellbio/allard/lab/pipelines/build_reference/annotate_UTRs
bash $P/run_utr_pipeline.sh /path/to/mygenome_utr_config.sh --dry-run
```

What to check in the output:
- `Inputs OK: N short-read, M long-read samples; K contigs`
- one `[dry-run] sbatch ...` line per stage with the resources you expect
- no `ERROR` lines. The warning `S06: ... fits the 'short' partition but 'priority' is set` is harmless.

The dry run also writes `<OUTPUT_DIR>/run_config.sh`, which every stage reads. If you want `alignments/` and `sc/` on scratch, create the symlinks now:

```bash
OUT=<your OUTPUT_DIR>; SCR=/n/scratch/users/${USER:0:1}/${USER}/<run_name>
mkdir -p $SCR/alignments $SCR/sc
ln -s $SCR/alignments $OUT/alignments
ln -s $SCR/sc $OUT/sc
```

## Step 4: Launch

```bash
bash $P/run_utr_pipeline.sh /path/to/mygenome_utr_config.sh
```

It submits every stage with dependencies and prints the job IDs and a `Cancel:` line. Job names are `utr_<stage>`; logs are in `<OUTPUT_DIR>/logs/`.

```bash
squeue -u $USER -o '%.12i %.26j %.8T %.10M %.10l %R'
sacct -u $USER -S today -X -o JobID,JobName%26,State,Elapsed,MaxRSS | grep utr_
```

A full run on a 800 Mb genome with 37 bulk libraries and 4 single-cell libraries took a few hours, dominated by alignment (stage 2 up to about 1.5 h per library, stage 14 about 1-1.5 h per library). The index build took about 8 minutes.

**Restarting.** Finished per-sample array tasks are skipped on a rerun. A finished STAR index is skipped. To redo them after changing parameters, add `--force`. To start part-way, use `--start-from N`; the outputs of the earlier stages must exist.

---

## Step 5: Check the result
In this order:

```bash
F=<OUTPUT_DIR>/final; PRJ=<PROJECT_NAME>
cat $F/$PRJ.validation_report.txt        # must start with VALIDATION: PASS
cat $F/$PRJ.summary.txt
cat <OUTPUT_DIR>/reference/normalize_report.txt
cat <OUTPUT_DIR>/reference/normalize_report.txt.skipped.tsv   # ideally only the header
awk -F'\t' 'NR>1{print $22}' $F/$PRJ.end_audit.tsv | sort | uniq -c | sort -k1,1nr   # decisions
```

What to look for:
- **`VALIDATION: PASS` with 0 error categories.** Warnings are listed with example IDs.
- **The skipped list is empty or small.** A big one means the annotation and genome disagree.
- **"reference transcripts with changed ends"** is plausible for your data. Elysia had about 55%.
- **Decision counts.** A large `no_assembly_support` share means weak bulk evidence. Many `suspect_extension` rows in `candidate_unannotated_regions.tsv` point to unannotated transcribed regions next to genes.
- **The IDs.** `reference_gene_id_changed` should never appear.

> The checks above tell you the output is **internally consistent**. They do not tell you the extensions are biologically right. The practical test is to build your mapping reference and compare gene counts against the old annotation on the same single-cell library.

---

## Recipes

### A. A new genome, first time
1. Copy the template and fill in the genome, annotation, sample table and single-cell table (steps 1-2).
2. Dry run, then launch (steps 3-4).
3. Check the result (step 5). If the validation fails, read the error first and fix the cause before rerunning.

### B. Add a missing mitochondrial genome
Use this when the organelle sequence is **not** in your assembly. You supply a FASTA and a GTF (a curated annotation; a donor-based annotation from a related species worked for Elysia). In the config:

```bash
ORGANELLE_FASTA="/path/to/organelle.fa"
ORGANELLE_GTF="/path/to/organelle.gtf"
```

Use a **new `OUTPUT_DIR`**. Adding a contig changes the genome, so the index and all alignments are redone. In the Elysia test the first stage-0 check was that the combined `reference/genome.fa` is a real file, its first bytes match your original assembly, and `reference.gtf` is the old file plus the organelle lines. Afterwards check that all organelle ends say `organelle_contig_not_extended` and that the genes appear in `final/references/`.

> **Does not replace an existing contig.** If the organelle contig is already in the assembly (even badly annotated), the current options cannot swap its sequence or its genes. Use `ORGANELLE_CONTIGS` to stop it being extended, and annotate it separately for now.

### C. Rerun with different thresholds, without realigning
The scan stores the extension at every threshold in `evidence/sc_ends.tsv`. Change `SC_THRESHOLD` (one of `SC_DEPTH_GRID`) in a new config and run from stage 9 in a **new `OUTPUT_DIR`** that symlinks the earlier `evidence/` is **not** supported by the launcher. The reliable way is to launch with `--start-from 9` in the same `OUTPUT_DIR` after copying `final/` elsewhere, because stage 9 and 13 overwrite `final/`. Always back up `final/` first.

### D. Extend only some transcripts (the restricted pass)
This is the method used to extend only the transcripts a hybrid annotation added to priCar2. It was tested only on that case.

1. **Build the scope list and a filtered GTF** (leaves your input untouched). Excluded contigs and contigs missing from the genome index are removed from the pipeline copy:
   ```bash
   python3 $P/scripts/make_extend_list.py --gtf <hybrid.gtf> --fai <genome.fa.fai> \
     --prefixes "Pc2H_G Pc2H_N Pc2H_A" --exclude-contigs "chrM" \
     --out-list <run>/input/extend_scope.tsv --out-gtf <run>/input/filtered.gtf
   ```
   With no `--out-list` / `--out-gtf` it only prints counts. Transcript IDs that you want frozen must not be in the list (for example, remove base-annotation IDs).
2. **Make a config** with `ANNOTATION` = the filtered GTF, `EXTEND_ONLY_TRANSCRIPTS` = the scope list, `EXT_5P_ENABLED="no"`, `NOVEL_MIN_ASSEMBLIES` and `NOVEL_SE_MIN_ASSEMBLIES` set very high (for example 1000000, which switches novel models off), `MAKE_REFERENCES="no"`, and a new `OUTPUT_DIR` and `ID_PREFIX`.
3. **Reuse earlier inputs** by symlinking the earlier run's per-sample `assemblies/short`, `assemblies/unguided` and single-cell `sc/<library>` folders into the new `OUTPUT_DIR`. **This is valid only if the genome sequence is identical to the earlier run's.** Symlink the subfolders, not the whole folders, so nothing can be written into the old run.
4. **Dry run**, then run **stage 0 alone**. `--start-from 17` skips stage 0, and stage 6 would not wait for it:
   ```bash
   sbatch -A allard_coa431 -p short -c 1 --mem=2G -t 00:10:00 -J utr_preflight \
     -o <run>/logs/preflight_%j.out -e <run>/logs/preflight_%j.err \
     $P/slurm/00_preflight.sh <run>/run_config.sh
   ```
5. **Check stage 0:** every ID in the scope list must be in `reference/reference.gtf` (stage 9 stops otherwise), and no excluded contig should be present.
6. **Launch the rest:** `bash $P/run_utr_pipeline.sh <config> --start-from 17`. Stage 17 must rerun, because the scan file has to match the new annotation.
7. **Check:** `final/<project>.validation_report.txt` must pass. In `evidence/end_audit.tsv`, ends of transcripts outside the scope must all be unchanged.
8. **Apply the extensions to your original GTF:**
   ```bash
   python3 $P/scripts/apply_extensions.py --gtf <original.gtf> \
     --end-audit <run>/evidence/end_audit.tsv --scope-list <run>/input/extend_scope.tsv \
     --out <run>/applied/new.gtf --edits-out <run>/applied/edits_applied.tsv \
     --info-out <run>/applied/apply_info.json --tag utr_ext_v1
   ```
   Only the changed transcript line, outermost exon and gene span differ from the original. Every other line is byte-identical, including attributes, IDs and contigs the pass did not see. The script refuses to run when:
   - the input already carries the `##UTR_EXTENSION_PASS` tag line (it can only be run once on a file)
   - an edit would create a new same-strand gene overlap
   - an edit moves an end inward
   - an edited transcript has features other than `transcript` and `exon` (CDS or UTR lines would go out of date)

   The output starts with the tag line `##UTR_EXTENSION_PASS tag=... input_md5=...`. I have not tested every downstream tool on it. If one rejects the line, delete it from your copy, though then the rerun guard no longer works. Run `gffread -E` on the result, and your own validators, before using it.

### E. Resizing resources
After a run, `python3 $P/scripts/report_resource_usage.py <OUTPUT_DIR>` and set the `S##_` lines in your config from its suggestions. Keep a copy of the old config first.

---

## Using the output for Cell Ranger, STAR or other tools
Build your tool's reference from `final/references/` (reference genes with extended UTRs) and the genome FASTA. If you used `ORGANELLE_FASTA`, the genome must include the organelle contig, so use `reference/genome.fa` or the link in `final/references/`, **not** your original FASTA.

Earlier lab references were built with plain `cellranger mkref --genome --fasta --genes`, with no `mkgtf` filter. The scripts are in `genomes/searobin_2026/cellranger_refs/scripts/`. If you filter by biotype, remember that the pipeline's GTFs carry no `gene_biotype`.

---

## Example

```bash
source "$(conda info --base)/etc/profile.d/conda.sh"; conda activate transcriptomes
P=/n/data1/hms/cellbio/allard/lab/pipelines/build_reference/annotate_UTRs
CFG=/n/data1/hms/cellbio/allard/lab/elissa/eclarki/utr_annot/eclarki_utr_mito_config.sh

# make sure nothing from this pipeline is queued
squeue -u $USER -h -o '%j' | grep -c '^utr_'

# test the config; nothing is submitted
bash ${P}/run_utr_pipeline.sh ${CFG} --dry-run

# (optional) send the big folders to scratch
OUT=/n/data1/hms/cellbio/allard/lab/elissa/genomes/eclarki/GCA_033675545.1/utr_annotation_mito
SCR=/n/scratch/users/${USER:0:1}/${USER}/eclarki_utr_mito_run
mkdir -p ${SCR}/alignments ${SCR}/sc
ln -s ${SCR}/alignments ${OUT}/alignments
ln -s ${SCR}/sc ${OUT}/sc

# run it
bash ${P}/run_utr_pipeline.sh ${CFG}

# watch it
squeue -u $USER -o '%.12i %.26j %.8T %.10M %.10l %R'

# afterwards
cat ${OUT}/final/eclarki_utr_mito.validation_report.txt
python3 ${P}/scripts/report_resource_usage.py ${OUT}
```

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `ERROR: <VAR> is not set in <config>` | Your config predates the option. Copy the line from the template. |
| `SHORT_READS_DIR not a directory` | The folder moved. Set it to `""` if `SAMPLES_TSV` is set. |
| `reads file missing/empty` | A FASTQ in the sample table moved or was renamed. Fix the paths in the table. |
| `ERROR: contig name ... already present` in stage 0 | The `ORGANELLE_FASTA` contig name is already in your assembly. Rename it, or use `ORGANELLE_CONTIGS` instead. |
| Stage 0 skipped list is long | The annotation uses contig names that are not in the FASTA, or has invalid exons. Check the names. |
| `output gene_id ... is produced by two different gene features` | Stage 0 (GFF3). Choose another `GFF3_GENE_ID_ATTR`, usually `ID`. |
| `... does not match the reference GTF for N of M transcripts` in stage 9 | `sc_ends.tsv` was made against a different annotation. Rerun from stage 17. |
| `--extend-only-transcripts lists N ids that are not in the reference` | Stage 0 dropped some of them. Compare your list with `reference/reference.gtf`. |
| `single-cell scan missing` in stage 9 | Stage 17 did not run. Start from 17 or earlier. |
| Job killed with `OUT_OF_MEMORY` or a time-out | Raise `S##_MEM` or `S##_TIME` in your config, then rerun with `--start-from` that stage. |
| Stage 6 starts before stage 0 finishes after `--start-from 17` | Stage dependencies on skipped stages are dropped. Run stage 0 alone first. |
| No log and no job | A launcher error before submission. Rerun with `--dry-run` to see it. |
| Validation `FAIL` | Read the first error category. Errors are about reference integrity or new overlaps, not about thresholds. |

## Where things are

```less
<OUTPUT_DIR>/
├── run_config.sh              ← config as run (your file + resolved paths)
├── manifest/                  ← sample lists as used
├── reference/                 ← genome.fa(.fai), reference.gtf, normalize_report*
├── star_index/
├── alignments/                ← often a symlink to scratch
├── assemblies/{short,long,unguided,unguided_long}/
├── sc/<library>/              ← single-cell BAMs, bins, strand QC (often a symlink)
├── merge/                     ← StringTie merge and gffcompare
├── evidence/                  ← end_audit.tsv, sc_ends.tsv, ref_evidence.jsonl, novel candidates
├── logs/                      ← <stage>_<jobid>.out/.err
├── .status/                   ← done markers and jobs.tsv
└── final/                     ← the deliverables (see the How It Works page)
    └── references/