## UTR Annotation Pipeline: How To Use It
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

Stages (in run order):
  0 preflight  1 star_index  2 align_short  3 assemble_short  4 align_long  5 assemble_long
  6 sc_align  7 assemble_unguided  8 assemble_unguided_long  9 sc_bins  10 sc_scan
  11 merge_match  12 sqanti_qc  13 coverage  14 apply_policy
  15 orf_prep  16 orf_homology  17 orf_predict  18 finalize  19 references
```

You only ever edit **your own copy of the config**. The launcher is permanent; no project settings are hard-coded in it.

## General notes
- Use the `transcriptomes` conda environment: `source "$(conda info --base)/etc/profile.d/conda.sh"; conda activate transcriptomes`.
- Use absolute paths everywhere in the config.
- Run `set +H` first if you paste commands containing `!`.
- **Always start with `--dry-run`.** It checks the config and inputs, prints every `sbatch` line, and submits nothing.
- **Do not edit `slurm/` or `scripts/` while any `utr_` job is queued.** Jobs read those files when they start. Check with `squeue -u $USER -h -o '%j' | grep -c '^utr_'`.
- **`--start-from N` with N above 0 skips stage 0.** Stages that depended on it then start immediately. If you need a fresh `reference/` in a new `OUTPUT_DIR`, submit stage 0 on its own first (see recipe D).
- Big per-run folders (`alignments/`, `sc/`) are best symlinked to scratch (`/n/scratch/users/${USER:0:1}/${USER}/...`) **before** the first run. The Elysia run needed about 155 GB and 27 GB. Scratch files are deleted after about 30 days.

---

## Step 1: Gather your inputs

| Input | Notes |
|---|---|
| Genome FASTA | Uncompressed (`.gz` is refused). Contig names must match your annotation. |
| Annotation | GTF or GFF3. For UTR features it needs CDS records. |
| Sample table (or read folder) | See below |
| Single-cell read 2 FASTQs | Optional but recommended; gives the 3' evidence |
| Organelle FASTA and GTF | Only if the organelle genome is missing or unannotated |

### The sample table
Tab-separated, with a header, one row per library:

```less
sample_id  assay      layout  strandedness  fastq_1  fastq_2  bam  minimap2_preset
fin-1      short_rna  paired  unstranded    /path/fin-1_R1.fq.gz  /path/fin-1_R2.fq.gz  NA  NA
fin-2      short_rna  paired  rf            /path/fin-2_R1.fq.gz  /path/fin-2_R2.fq.gz  NA  NA
```

`assay` is `short_rna` or `long_rna`. Strandedness must be given for every library (`unstranded`, `rf`, `fr` for short reads) and **cannot be guessed from file names**. If you do not know the kit, `unstranded` is the safe label. With `RNA_CHECK="skip"`, a short-read library that does not look like RNA stays in the table but is skipped at stage 2 (see "Check that your libraries are RNA" below).

You can leave `SAMPLES_TSV=""` and set `SHORT_READS_DIR` (and optionally `LONG_READS_DIR`) instead. The launcher then writes `samples.generated.tsv` from the file names, prints it, and stops. Check the pairing and sample IDs, then rerun the **same command with `--accept-samples`**. To change anything, copy the generated table, edit it, and point `SAMPLES_TSV` at the copy.

> **If `SAMPLES_TSV` is set, `SHORT_READS_DIR` and `LONG_READS_DIR` must still be empty or existing folders.** The launcher checks them even when it does not use them. If your reads moved, set them to `""`.

### The single-cell table
Tab-separated, **no header**: `library_id<TAB>R2.fastq.gz[,R2b.fastq.gz,...]`. Leave `SC_SAMPLES_TSV=""` to skip the single-cell stages (6, 9, 10). Without them there is no 3' single-cell evidence, and the pipeline relies on bulk evidence alone. The RNA check does not look at single-cell libraries.

### Check that your libraries are RNA
Before aligning each short-read library in full, stage 2 aligns its first 1,000,000 reads and counts splices per read. Real RNA is spliced; DNA is not. A library below `RNA_MIN_SPLICES_PER_READ` (0.02) is skipped when `RNA_CHECK="skip"`: no full alignment, no assembly, and it is left out of the merge. This exists because one of the 37 Elysia bulk libraries was DNA-seq. How it works and what it does not cover: see the How It Works page.

After the run, read `final/<project>.rna_check.tsv`. Every library you expected to be RNA should say `pass`. The per-library rows in `<OUTPUT_DIR>/manifest/rna_check/` hold the library ID, reads checked, splices counted, splices per read, the minimum, and the verdict (`pass` or `skipped_not_rna` seen so far). If a real RNA library is skipped, set `RNA_CHECK="warn"` or lower `RNA_MIN_SPLICES_PER_READ` in your config and rerun. The rerun logic was tested with stub tools, not on a full run.

---

## Step 2: Make your config
Copy the **current** template and edit the copy. Keep your config somewhere permanent (for example `elissa/<species>/utr_annot/`) because it is the record of what you ran.

```bash
P=/n/data1/hms/cellbio/allard/lab/pipelines/build_reference/annotate_UTRs
cp $P/utr_config_TEMPLATE.sh /path/to/mygenome_utr_config.sh
```

> **Configs written before the renumbering do not work.** They lack `STAGE_NUMBERING="v2"` and their `S##_` resource lines belong to the old stage numbers, so the launcher refuses them. Start from the current template and copy the resource values **by stage name**.

Every option in the template has a comment. The launcher stops and names any setting that is missing. The ones you will touch most:

| Setting | Meaning |
|---|---|
| `PROJECT_NAME` | Prefix of the final files. Letters, digits, `_ . -` only. |
| `OUTPUT_DIR` | The run folder. **Use a new one per run.** |
| `SCRATCH_DIR` | `/n/scratch/users/${USER:0:1}/${USER}` |
| `ID_PREFIX` | Namespace for **new** genes and transcripts, e.g. `EcUTR`. Letters and digits, starting with a letter. Must not clash with existing IDs. |
| `GENOME_FASTA`, `ANNOTATION` | Absolute paths |
| `ANNOTATION_FORMAT` | `auto`, `gtf` or `gff3` |
| `GFF3_GENE_ID_ATTR`, `GFF3_TRANSCRIPT_ID_ATTR`, `STRIP_ID_PREFIXES` | Matter for GFF3, or to strip prefixes such as `gene-` and `rna-` from output IDs. Stage 0 stops if two genes would get the same ID. |
| `SAMPLES_TSV`, `SC_SAMPLES_TSV` | See step 1 |
| `SHORT_STRANDEDNESS`, `LONG_STRANDEDNESS` | Used only when the table is generated |
| `STAR_SJDB_OVERHANG` | Read length minus 1 (149 for 150 bp reads) |
| `EXT_5P_ENABLED` | `yes`/`no`. 5' extension uses bulk evidence only. |
| `EXT_BOUND_RULE`, `EXT_GENE_BUFFER_BP` | `stop_at_gene`; the Elysia run used 50 |
| `EXT_CAP_MODE`, `EXT_CAP_3P_BP`, `EXT_CAP_5P_BP` | The Elysia run used `fixed`, 10000, 0. **The template default is no cap.** |
| `EXT_MIN_ASSEMBLIES` | Assemblies that must support an end (2) |
| `SC_MAX_READS`, `SC_THRESHOLD`, `SC_SCAN_MAX_BP`, `SC_DEPTH_GRID` | Single-cell scan. `SC_THRESHOLD` must be one of `SC_DEPTH_GRID`. |
| `EXT_SUSPECT_ACTION`, `EXT_SUSPECT_MIN_BP`, `EXT_SUSPECT_FALLBACK` | Runaway handling. Keep `EXT_CAP_3P_BP` at or above `EXT_SUSPECT_MIN_BP`. |
| `NOVEL_MIN_ASSEMBLIES`, `NOVEL_SE_MIN_ASSEMBLIES` | Evidence needed for new genes |
| `CDS_MODE` | `reference` (no CDS for novel models) or `transdecoder` |
| `USE_COVERAGE_EVIDENCE` | Template default `yes`; the Elysia run used `no` |
| `MAKE_REFERENCES` | `yes` to write `final/references/` |
| `S00_…` to `S19_…` | Partition, time, memory, CPUs for each stage (numbers are the new stage numbers) |
| `ORGANELLE_FASTA`, `ORGANELLE_GTF`, `ORGANELLE_CONTIGS` | Organelle options (empty = off) |
| `EXTEND_ONLY_TRANSCRIPTS` | Restricted pass (empty = off) |
| `RNA_CHECK` | `skip` (leave a library that does not look like RNA out of the whole run), `warn` (record the verdict but keep it) or `off`. The template sets `skip`. Unlike other settings, a config that lacks it is accepted and the check is off. |
| `RNA_MIN_SPLICES_PER_READ`, `RNA_CHECK_READS` | 0.02 and 1000000 (template values) |

> **Single-cell thresholds are summed read depths over all libraries at the `SC_MAX_READS` cap.** They are **not** normalised. Changing the cap or the number of libraries changes what a given value means.

**Resources.** O2 `short` allows 12 hours. The launcher refuses requests above the per-job limits in `utils.sh` (250 GB, and a CPU cap), and any `short` request over 12 h. Request what each job needs; the lab prefers small jobs not to over-request. After a run, `scripts/report_resource_usage.py <OUTPUT_DIR>` prints peak memory, CPU efficiency and suggested sizes per stage. Stages that run a minute or two give unreliable suggestions. The RNA check runs inside the stage 2 job and has no stage of its own, so size `S02_` for the full alignment.

---

## Step 3: Dry run

```bash
source "$(conda info --base)/etc/profile.d/conda.sh"; conda activate transcriptomes
P=/n/data1/hms/cellbio/allard/lab/pipelines/build_reference/annotate_UTRs
bash $P/run_utr_pipeline.sh /path/to/mygenome_utr_config.sh --dry-run
```

Check the output for:
- `Inputs OK: N short-read, M long-read samples; K contigs`
- one `[dry-run] sbatch ...` line per stage, with the resources you expect
- no `ERROR` lines. The warning `S11: ... fits the 'short' partition but 'priority' is set` is harmless.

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

It submits every stage with dependencies and prints the job IDs and a `Cancel:` line. Job names are `utr_<stage name>`; logs are in `<OUTPUT_DIR>/logs/`.

```bash
squeue -u $USER -o '%.12i %.26j %.8T %.10M %.10l %R'
sacct -u $USER -S today -X -o JobID,JobName%26,State,Elapsed,MaxRSS | grep utr_
```

The Elysia run (800 Mb genome, 37 bulk and 4 single-cell libraries) took about 4.5 hours from the first stage to the last, dominated by alignment (stage 2 up to about 1.5 h per library, stage 6 about 1-1.5 h per library). The STAR index took 8 minutes. The RNA check added about 45 s on one RNA library; a skipped library cost about 1 minute in total.

**Restarting.** Finished per-sample array tasks are skipped on a rerun, as is a finished STAR index. To redo them after changing parameters, add `--force`. To start part-way, use `--start-from N`; the outputs of earlier stages must exist.

---

## Step 5: Check the result
In this order:

```bash
F=<OUTPUT_DIR>/final; PRJ=<PROJECT_NAME>
cat $F/$PRJ.validation_report.txt        # must start with VALIDATION: PASS
cat $F/$PRJ.summary.txt
cat $F/$PRJ.rna_check.tsv                # input RNA check: which libraries were skipped
cat <OUTPUT_DIR>/reference/normalize_report.txt
cat <OUTPUT_DIR>/reference/normalize_report.txt.skipped.tsv   # ideally only the header
awk -F'\t' 'NR>1{print $22}' $F/$PRJ.end_audit.tsv | sort | uniq -c | sort -k1,1nr   # decisions
```

What to look for:
- **`VALIDATION: PASS` with 0 error categories.** Warnings are listed with example IDs.
- **The skipped list is empty or small.** A big one means the annotation and genome disagree.
- **"reference transcripts with changed ends"** should be plausible for your data (Elysia: 55%).
- **Decision counts.** A large `no_assembly_support` share means weak bulk evidence. Rows in `candidate_unannotated_regions.tsv` point to unannotated transcribed sequence next to genes.
- **IDs.** `reference_gene_id_changed` should never appear.
- **The RNA check.** Every library you expect to be RNA should say `pass` in `rna_check.tsv`. A skipped library means it looks like DNA or another non-RNA library; check what it is.

> These checks show the output is **internally consistent**. They do not show the extensions are biologically right. The practical test is to build your mapping reference and compare gene counts against the old annotation on the same single-cell library. This has not yet been done for the references from the runs so far.

---


## Recipes

### A. A new genome, first time
1. Copy the template and fill in the genome, annotation, sample table and single-cell table (steps 1-2).
2. Dry run, then launch (steps 3-4).
3. Check the result (step 5). If validation fails, read the first error and fix the cause before rerunning.

### B. Add a missing mitochondrial genome
Use this when the organelle sequence is **not** in your assembly. You supply a FASTA and a GTF (a donor-based annotation from related species worked for Elysia). In the config:

```bash
ORGANELLE_FASTA="/path/to/organelle.fa"
ORGANELLE_GTF="/path/to/organelle.gtf"
```

Use a **new `OUTPUT_DIR`**. Adding a contig changes the genome, so the index and all alignments are redone. After stage 0, check that `reference/genome.fa` is a real file whose first bytes match your original assembly, and that `reference.gtf` is the old file plus the organelle lines. After the run, check that all organelle ends say `organelle_contig_not_extended` and that the genes appear in `final/references/`.

> **This does not replace an existing contig.** If the organelle contig is already in the assembly (even badly annotated), these options cannot swap its sequence or its genes. Use `ORGANELLE_CONTIGS` to stop it being extended, and annotate it outside the pipeline.

### C. Rerun the decisions at a different single-cell threshold (not yet tested)
The scan stores the extension at every threshold in `evidence/sc_ends.tsv`, so no realignment is needed. In principle only the decision stage and later stages need rerunning:
1. **Back up first.** Stages 14 and 18 overwrite `final/` and parts of `evidence/`:
   ```bash
   cp -r <OUTPUT_DIR>/final <OUTPUT_DIR>/final_thr1
   cp -r <OUTPUT_DIR>/evidence <OUTPUT_DIR>/evidence_thr1
   ```
2. Change `SC_THRESHOLD` in your config (it must be one of `SC_DEPTH_GRID`).
3. `bash $P/run_utr_pipeline.sh <config> --start-from 14`

This route has not been run. In particular, it is unconfirmed that the finalize stage overwrites cleanly. To compare thresholds without touching a finished run, copy the whole `OUTPUT_DIR` first.

### D. Extend only some transcripts (the restricted pass)
Use this to extend only a chosen subset of transcripts, for example the ones a newer annotation added, without re-deciding the rest. The repository's toy tests cover it. It has been run once on a real annotation; those results are not reported here.

1. **Build the scope list and a filtered GTF.** The input is never modified. Excluded contigs, and contigs missing from the genome index, are removed from the pipeline's copy:
   ```bash
   python3 $P/scripts/make_extend_list.py --gtf <annotation.gtf> --fai <genome.fa.fai> \
     --prefixes "<ID prefixes of the transcripts to extend>" --exclude-contigs "<contigs to leave out>" \
     --out-list <run>/input/extend_scope.tsv --out-gtf <run>/input/filtered.gtf
   ```
   Without `--out-list` and `--out-gtf` it only prints counts. Remove from the list any ID you want frozen. `apply_extensions.py` refuses transcripts that have CDS or UTR lines, so remove any such ID from the list.
2. **Make a config** with `ANNOTATION` = the filtered GTF and `EXTEND_ONLY_TRANSCRIPTS` = the scope list. Set `EXT_5P_ENABLED="no"`, `NOVEL_MIN_ASSEMBLIES` and `NOVEL_SE_MIN_ASSEMBLIES` to 1000000 (this switches novel models off), `MAKE_REFERENCES="no"`, and use a new `OUTPUT_DIR` and `ID_PREFIX`.
3. **Reuse earlier inputs** by symlinking the earlier run's `assemblies/short`, `assemblies/unguided` and single-cell `sc/<library>` folders into the new `OUTPUT_DIR`. **This is valid only if the genome sequence is identical to the earlier run's.** Link the subfolders, not the whole folders, so nothing can be written into the old run.
4. **Dry run**, then run **stage 0 alone**:
   ```bash
   sbatch -A allard_coa431 -p short -c 1 --mem=2G -t 00:10:00 -J utr_preflight \
     -o <run>/logs/preflight_%j.out -e <run>/logs/preflight_%j.err \
     $P/slurm/00_preflight.sh <run>/run_config.sh
   ```
5. **Check stage 0:** every ID in the scope list must be in `reference/reference.gtf` (stage 14 stops otherwise), and no excluded contig should be present.
6. **Launch the rest:** `bash $P/run_utr_pipeline.sh <config> --start-from 10`. Stage 10 must rerun, because the scan file has to match the new annotation. This submits stages 10, 11, 14 and 18.
7. **Check:** `final/<project>.validation_report.txt` must pass. In `evidence/end_audit.tsv`, ends of transcripts outside the scope must all be unchanged.
8. **Apply the extensions to your original GTF:**
   ```bash
   python3 $P/scripts/apply_extensions.py --gtf <original.gtf> \
     --end-audit <run>/evidence/end_audit.tsv --scope-list <run>/input/extend_scope.tsv \
     --out <run>/applied/new.gtf --edits-out <run>/applied/edits_applied.tsv \
     --info-out <run>/applied/apply_info.json --tag utr_ext_v1
   ```
   Only the changed transcript line, outermost exon and gene span differ from the original; every other line is byte-identical. The script refuses to run when:
   - the input already carries the `##UTR_EXTENSION_PASS` tag line (it runs once per file)
   - an edit would create a new same-strand gene overlap
   - an edit moves an end inward
   - an edited transcript has features other than `transcript` and `exon`

   The output's first line is `##UTR_EXTENSION_PASS tag=... input_md5=...`. Cell Ranger `mkref` 10.0.0 has not yet been tested with this line. If a tool rejects it, delete the line from your copy (the rerun guard then no longer protects that copy). Run `gffread -E` and your own validators on the result before using it. The transcript FASTA must be regenerated, because exon coordinates changed.

### E. Resize resources
After a run, `python3 $P/scripts/report_resource_usage.py <OUTPUT_DIR>`, then edit the `S##_` lines in your config from its suggestions. Keep a copy of the old config.

---

## Using the output for Cell Ranger, STAR or other tools
Build your tool's reference from `final/references/` (reference genes with extended UTRs) and the genome FASTA. If you used `ORGANELLE_FASTA`, the genome must include the organelle contig, so use `reference/genome.fa` or the link in `final/references/`, **not** your original FASTA.

Earlier lab references were built with plain `cellranger mkref --genome --fasta --genes` and no `mkgtf` filter (scripts in `genomes/searobin_2026/cellranger_refs/scripts/`). The pipeline's GTFs carry no `gene_biotype`, so a biotype filter would not work on them.

---

## Example

```bash
source "$(conda info --base)/etc/profile.d/conda.sh"; conda activate transcriptomes
P=/n/data1/hms/cellbio/allard/lab/pipelines/build_reference/annotate_UTRs
CFG=/n/data1/hms/cellbio/allard/lab/elissa/eclarki/utr_annot/eclarki_utr_mito_config.sh   # an OLD-numbering config: convert before reuse

# make sure nothing from this pipeline is queued
squeue -u $USER -h -o '%j' | grep -c '^utr_'

# test the config; nothing is submitted
bash ${P}/run_utr_pipeline.sh ${CFG} --dry-run

# (optional) send the big folders to scratch
OUT=/path/to/OUTPUT_DIR
SCR=/n/scratch/users/${USER:0:1}/${USER}/my_run
mkdir -p ${SCR}/alignments ${SCR}/sc
ln -s ${SCR}/alignments ${OUT}/alignments
ln -s ${SCR}/sc ${OUT}/sc

# run it
bash ${P}/run_utr_pipeline.sh ${CFG}

# watch it
squeue -u $USER -o '%.12i %.26j %.8T %.10M %.10l %R'

# afterwards
cat ${OUT}/final/<project>.validation_report.txt
python3 ${P}/scripts/report_resource_usage.py ${OUT}
```

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `STAGE_NUMBERING=v2 is missing` | The config predates the renumbering. Start from the current template. |
| `ERROR: <VAR> is not set in <config>` | Your config predates the option. Copy the line from the template. |
| `SHORT_READS_DIR not a directory` | The folder moved. Set it to `""` if `SAMPLES_TSV` is set. |
| `reads file missing/empty` | A FASTQ in the sample table moved or was renamed. Fix the paths in the table. |
| `ERROR: contig name ... already present` in stage 0 | The `ORGANELLE_FASTA` contig name is already in your assembly. Rename it, or use `ORGANELLE_CONTIGS`. |
| Stage 0 skipped list is long | The annotation uses contig names that are not in the FASTA, or has invalid exons. |
| `output gene_id ... is produced by two different gene features` | Stage 0 with GFF3. Choose another `GFF3_GENE_ID_ATTR`, usually `ID`. |
| `... does not match the reference GTF for N of M transcripts` in stage 14 | `sc_ends.tsv` was made against a different annotation. Rerun from stage 10. |
| `--extend-only-transcripts lists N ids that are not in the reference` | Stage 0 dropped some of them. Compare your list with `reference/reference.gtf`. |
| `single-cell scan missing` in stage 14 | Stage 10 did not run. Start from 10 or earlier. |
| Job killed with `OUT_OF_MEMORY` or a time-out | Raise `S##_MEM` or `S##_TIME` in your config, then rerun with `--start-from` that stage. |
| A stage starts before stage 0 finishes after `--start-from N` | Dependencies on skipped stages are dropped. Run stage 0 alone first. |
| No log and no job | A launcher error before submission. Rerun with `--dry-run` to see it. |
| Validation `FAIL` | Read the first error category. Errors are about reference integrity or new overlaps, not about thresholds. |
| A library is missing from the results and `rna_check.tsv` says `skipped_not_rna` | Its splices per read were below `RNA_MIN_SPLICES_PER_READ`, so it does not look like RNA. Check what the library is. If it is real RNA (for example from a genome with very few introns), set `RNA_CHECK="warn"` or lower the threshold, then rerun. |
| Launcher stops on `RNA_CHECK` | The value must be `skip`, `warn` or `off`. |

## Where things are

```less
<OUTPUT_DIR>/
├── run_config.sh              ← config as run (your file + resolved paths)
├── manifest/                  ← sample lists as used; rna_check/ holds the per-library verdicts
├── reference/                 ← genome.fa(.fai), reference.gtf, normalize_report*
├── star_index/
├── alignments/                ← often a symlink to scratch
├── assemblies/{short,long,unguided,unguided_long}/
├── sc/<library>/              ← single-cell BAMs, bins, strand QC (often a symlink)
├── merge/                     ← StringTie merge and gffcompare
├── evidence/                  ← end_audit.tsv, sc_ends.tsv, ref_evidence.jsonl, novel candidates
├── logs/                      ← <stage name>_<jobid>.out/.err
├── .status/                   ← done markers and jobs.tsv
└── final/                     ← the deliverables (see the How It Works page)
    └── references/
```