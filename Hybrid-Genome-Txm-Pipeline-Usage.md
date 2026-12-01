This page explains how to run the pipeline. For what each step does, see **Hybrid Reference Pipeline: How It Works**.

## Hybrid Reference Pipeline: Running It
The pipeline is located on O2 at:
`/n/data1/hms/cellbio/allard/lab/pipelines/build_reference/hybrid_genome_txm`

## Before you start
You need:

1. A **genome FASTA** and a **base annotation GTF**. For us the GTF is the output of the UTR pipeline (`annotate_UTRs`), so run that first.
2. A **de novo transcriptome** (nucleotide FASTA).
3. A finished **UTR-pipeline run directory** (`UTR_RUN_DIR`) with `alignments/short/*/*_SJ.out.tab`. For single-cell evidence it also needs `sc/*/*_SJ.out.tab` and the stranded BAMs (`*.fwd.bam`, `*.rev.bam`, each with `.bins`).
4. Protein hits for your transcripts (Diamond/BLAST outfmt 6), and optionally `nr` hits and a taxonomy dump for the contamination screen.
5. The `transcriptomes` conda environment. The launcher activates it.

> **Check your paths first.** A renamed directory breaks config paths silently until pre-flight. On priCar2, `sea_robin_txm` became `pcar_ganglia_txm`, and both the transcriptome and `TRANSCRIPT_NR_HITS` pointed at the old name. Run `--preflight-only` before anything else. Pre-flight checks the transcriptome, but not every path in the config, so `grep` your config for old directory names too.

## Making a config
Copy an existing config from `/n/data1/hms/cellbio/allard/lab/elissa/sea_robins/hybrid_ref/` (for example `priCar2_hyb_config.sh`) and change the paths and prefixes. A config is a bash file of `VARIABLE="value"` lines.

**Required:**
```
PROJECT_NAME="priCar2_hyb"
OUTPUT_DIR="/path/to/hybrid_reference/priCar2_hyb"
SCRATCH_DIR="/n/scratch/users/e/els8255/hybrid_ref"
GENOME_FASTA="/path/to/priCar2.fa"
BASE_ANNOTATION="/path/to/priCar2_utr.annotation.gtf"
TRANSCRIPTOME_FASTA="/path/to/transcriptome.mrna"
```

**Commonly set:**

| Variable | Default / example | What it does |
|---|---|---|
| `UTR_RUN_DIR` | | Finished UTR run; junction files and single-cell BAMs are taken from it |
| `BULK_SJ_FILES`, `SC_SJ_FILES` | | Explicit `SJ.out.tab` lists, used instead of `UTR_RUN_DIR` |
| `HYB_ID_PREFIX` | `Pc2H` | Prefix of added gene IDs |
| `CONTIG_PREFIX` | `U2` | Prefix of added contigs |
| `MINIMAP2_PRESET` | `splice:hq` | Transcript-to-genome alignment preset |
| `MIN_MAPQ`, `MIN_COV`, `MIN_IDENT` | 20, 0.70, 0.90 | Alignment filters. Placeholders: set them from your identity distribution |
| `SPLICE_TOLERANCE_BP`, `MIN_OVERLAP_BP` | 5, 20 | Matching tolerances against the base annotation |
| `UTRLIB_DIR` | `.../annotate_UTRs/scripts` | The UTR pipeline's script library, used by steps 2, 3 and 5 |
| `JUNCTION_MIN_LIBS` | 3 | Libraries needed per intron |
| `MAX_BAD_INTRONS` | 0 | Failing introns tolerated per transcript (see the warning on the How It Works page) |
| `MAX_INTRON_BP` | 50000 | Introns longer than this are flagged `long_intron` |
| `MERGE_SURVIVOR` | `five_prime` | Which gene survives a merge |
| `UNRESOLVED_STRAND_POLICY` | `single` | How unresolved-strand genes are handled |
| `SC_READ_LEN`, `SC_SENSE_FRAC`, `SC_MAX_CALL_ERROR` | 90, 0.9, 0.02 | Single-cell strand calling |
| `STRAND_VETO_ERR`, `SC_STRAND_USABLE` | 0.10, `yes` | Single-cell strand veto in gene selection |
| `NEAR_GENE_DISTANCE_BP` | 5000 | "Near a gene" distance (from the null-model enrichment) |
| `REF_PROTEIN_DB` | | Diamond database for reference protein hits |
| `PROTEIN_HITS`, `TRANSCRIPT_PROTEIN_HITS` | | Tabular protein hits for your transcripts |
| `CLUSTER_IDENTITY`, `CDHIT_THREADS` | 0.95, 1 | Clustering of unmapped transcripts |
| `CONTIG_STRONG_AALEN` | 300 | ORF length used for strong contigs [VERIFY exactly how] |
| `CONTAM_REFS` | `name=fasta ...` | Genomes for the contamination screen |
| `CONTAM_MIN_ID`, `CONTAM_WEAK_ID` | 0.93, 0.88 | Removal and flag cutoffs |
| `HOST_TAXID`, `TAXDUMP_DIR`, `TRANSCRIPT_NR_HITS` | | `nr` lineage labels for the screen |
| `UTR_HOLD_LONG_BP`, `UTR_HOLD_ANTISENSE` | 50000, `no` | Holds on UTR-model merges (step 8b) |
| `ORGANELLE_CONTIGS`, `ORGANELLE_MAX_OVERLAP` | `chrM`, 20 | Contigs and size for the organelle overlap allowance |

### Slurm sizing
Each step has four variables: `S<ID>_PARTITION`, `S<ID>_CPUS`, `S<ID>_MEM` and `S<ID>_TIME`, where the ID is the step ID (`S04c_MEM=1G`, `S03b_TIME=00:05:00`). Defaults when unset are `short`, 1 CPU, 4G and 30 min. Later lines in the config override earlier ones, so measured values can sit at the bottom. Size them from `seff <jobid>`.

`FORCE_PARTITION="priority"` sends every job to that partition and ignores `S<ID>_PARTITION`. Delete the line to use the per-step partitions.

> **Account.** The launcher does not pass `--account`, so jobs are charged to your default Slurm account. To use another, set it in your environment before launching (`export SBATCH_ACCOUNT=...`) [VERIFY on O2].

## Running it
Run the launcher with **bash**. It submits the Slurm jobs itself.

```less
Usage: bash run_hybrid_pipeline.sh <config.sh> [--start-from ID] [--stop-after ID]
                                   [--no-review] [--dry-run] [--preflight-only]

  <config.sh>       Project config (required)
  --preflight-only  Run the input checks, write <OUTPUT_DIR>/preflight.txt, and stop
  --dry-run         Print the sbatch command for every step without submitting
  --start-from ID   First step to submit (default 01). Earlier outputs must exist
  --stop-after ID   Last step to submit (default 05c, the review gate)
  --no-review       Remove the gate and run straight through to step 9

Step IDs: 1 2 3 3b 4 4b 4c 5a 5 5b 5c 6a 7a 7b 7 8 8b 9   (leading zero optional)
```

### The review gate
By default the launcher **stops after step 5c**. Open `<OUTPUT_DIR>/tables/<PROJECT>.edits_proposed.tsv`. It has one row per proposed edit, with a risk, a confidence and a `decision` column (`apply`, `hold` or `none`). Edit the `decision` column to approve or hold each row. Step 8 applies only rows with `decision = apply`. Then continue:

```bash
bash ${PIPE}/run_hybrid_pipeline.sh ${CFG} --start-from 6a
```

The gate only applies when your `--start-from` is at or before it, so starting from 6a runs through to step 9 with no further stop. `--no-review` removes the gate from a full run.

### What pre-flight checks
`scripts/check_inputs.py` runs before anything is submitted and exits 1 on any `[FAIL]`. It checks that the genome index, annotation, transcriptome and junction lists exist and are non-empty, that annotation contigs are in the genome, that transcript IDs are not duplicated, that each `ORGANELLE_CONTIGS` entry is in the genome index, and that `ORGANELLE_MAX_OVERLAP` is a non-negative integer. It also prints `[INFO]` lines (contig count, annotation features, transcript count, junction file counts). The report is `<OUTPUT_DIR>/preflight.txt`.

### What the launcher writes
Before pre-flight it rebuilds the lists in `<OUTPUT_DIR>/inputs/` from your config. After pre-flight it copies your config to `<OUTPUT_DIR>/config.used.sh` and writes `derived.sh`, which every step takes as its first argument.

- **`--preflight-only`** rewrites `preflight.txt` and the `inputs/` lists, then stops.
- **`--dry-run`** goes further and also rewrites `config.used.sh`, `derived.sh` and `inputs/versions.txt`.
- **Both write into `OUTPUT_DIR`.** Don't use them on a finished project directory unless you mean to.
- **Edit the config, never `config.used.sh`.** The launcher overwrites the copy at every launch. A step script run by hand before a launch uses the old copy.

### Commands
```bash
PIPE=/n/data1/hms/cellbio/allard/lab/pipelines/build_reference/hybrid_genome_txm
CFG=/n/data1/hms/cellbio/allard/lab/elissa/sea_robins/hybrid_ref/priCar2_hyb_config.sh

# 1. check inputs only
bash ${PIPE}/run_hybrid_pipeline.sh ${CFG} --preflight-only

# 2. see what would be submitted
bash ${PIPE}/run_hybrid_pipeline.sh ${CFG} --dry-run

# 3. run steps 01 to 05c, then stop at the review gate
bash ${PIPE}/run_hybrid_pipeline.sh ${CFG}

# 4. review tables/<PROJECT>.edits_proposed.tsv, then run 6a to 09
bash ${PIPE}/run_hybrid_pipeline.sh ${CFG} --start-from 6a

# restart a single failed step and everything after it
bash ${PIPE}/run_hybrid_pipeline.sh ${CFG} --start-from 04c --no-review
```

Jobs are named `hyb_<ID>_<name>` (for example `hyb_04c_gene_select`). Each step is submitted with `afterok` on the previous one. Watch them with:
```bash
squeue -u $USER -o "%.12i %.28j %.8T %.10M %R"
```
The launcher prints the job IDs and a `scancel` line for the whole chain. If any step fails and you have a `~/.forward` file, a small job named `hyb_check` sends one failure email. There is no success email [VERIFY: `SEND_EMAIL_SCRIPT`].

Logs are written to `<OUTPUT_DIR>/logs/<jobname>_<jobid>.out` and `.err`.

## Looking at the results
1. **Validation.** `references/<PROJECT>.validation.txt` must say PASS for every check. A FAIL means don't use the reference.
2. **gffread.** `.gffread_status.txt` should read `exit 0, 0 warning lines`.
3. **README.** `references/README.txt` has counts by class. Check them against what you expect.
4. **What was not added.** `tables/<PROJECT>.genes_not_applied.tsv` lists each locus, gene or transcript that was not added, with a reason (columns `level, id, gene, reason, detail`). `genes_pieces_not_applied.tsv` holds single-exon loci and attached fragments. `tables/<PROJECT>.gene_select.summary.txt` summarizes step 4c.
5. **Sidecar.** `references/review/*.sidecar.tsv` lists every added feature.

```bash
# genes by class in the final GTF
awk -F'\t' '$3=="gene"{c="reference"; if(match($9,/hybrid_class "[^"]+"/)) c=substr($9,RSTART+14,RLENGTH-15); n[c]++} END{for(c in n) print n[c], c}' references/<PROJECT>.annotation.gtf | sort -k1,1nr

# why loci and genes were not applied
cut -f4 tables/<PROJECT>.genes_not_applied.tsv | sort | uniq -c | sort -k1,1nr

# summary of gene selection
cat tables/<PROJECT>.gene_select.summary.txt
```

Helper scripts (run with `python3`):
- `scripts/count_novel.py <GTF> <TAG>` prints what was added by class. Classes it does not recognise are listed at the end.
- `scripts/validate_reference.py --gtf --velocity-gtf --base-gtf --fai --fasta --t2g --out` accepts the optional `--organelle-contigs`, `--organelle-max-overlap` and `--sidecar`.

## After the pipeline
1. **UTR pipeline again.** For priCar2 we ran the hybrid reference back through the UTR pipeline before building the index [VERIFY: how the rerun is invoked and which files it takes].
2. **Index.** Use `.genome.fa` with `.annotation.gtf` (or `.annotation.velocity_safe.gtf` for velocity). Rebuild the index after any change to the genome or GTF. An index built on an older genome no longer matches. The earlier priCar2 builds are recorded in `cellranger_refs/PROVENANCE.txt` (Cell Ranger 10.0.0) [VERIFY: the mkref arguments].
3. **`gene_biotype`.** `cellranger mkref` may filter on `gene_biotype`. If you add features with biotypes such as `Mt_rRNA`, check that your mkref call allows them.
4. **Count, then compare.** The README says no Cell Ranger, STAR or Salmon run had used the files when it was written. Compare per-feature counts for the added classes before trusting them.

## Troubleshooting
- **Pre-flight dies with `FileNotFoundError`.** A path in the config no longer exists. The traceback names it. Fix it and rerun `--preflight-only`.
- **A step is killed for memory or time.** Raise `S<ID>_MEM` or `S<ID>_TIME`, then rerun with `--start-from <ID>`. Check `seff <jobid>` first.
- **A job sits in the queue on the wrong partition.** Check `FORCE_PARTITION`.
- **A single-cell step is skipped.** The launcher found no stranded BAMs and `.bins` under `UTR_RUN_DIR/sc`. Fix the path or accept no single-cell evidence.
- **Many `unresolved` strand genes, or `mixed_motif_strand` in the summary.** You raised `MAX_BAD_INTRONS`, or there are few junction libraries.
- **Validator FAIL on same-strand overlaps.** Find which contig is involved. If it is an organelle, set `ORGANELLE_CONTIGS`. If it is a nuclear contig, it is a real problem. Report it.
- **Validator FAIL on the sidecar.** The sidecar and GTF disagree, usually because one was edited after step 8. Regenerate the sidecar from the final GTF.
- **README is missing a class.** A new class was added to the GTF. `make_readme.py` and `count_novel.py` now print unknown classes, but a class with a short description is better. Add it to the dictionary in `make_readme.py`.

## Example: a new species
```bash
# 1. copy a config and edit the paths, prefixes and sizing
cd /n/data1/hms/cellbio/allard/lab/elissa/sea_robins/hybrid_ref
cp priCar2_hyb_config.sh newSpecies_hyb_config.sh
# set PROJECT_NAME, OUTPUT_DIR, SCRATCH_DIR, GENOME_FASTA, BASE_ANNOTATION, TRANSCRIPTOME_FASTA,
#     UTR_RUN_DIR, HYB_ID_PREFIX, CONTIG_PREFIX, protein hit files, CONTAM_REFS, HOST_TAXID,
#     ORGANELLE_CONTIGS (if the genome has a mitochondrial contig)

PIPE=/n/data1/hms/cellbio/allard/lab/pipelines/build_reference/hybrid_genome_txm
CFG=$PWD/newSpecies_hyb_config.sh

# 2. check the inputs
bash ${PIPE}/run_hybrid_pipeline.sh ${CFG} --preflight-only
cat <OUTPUT_DIR>/preflight.txt

# 3. run to the review gate
bash ${PIPE}/run_hybrid_pipeline.sh ${CFG}

# 4. when the jobs finish, review the proposed edits, then continue
less <OUTPUT_DIR>/tables/newSpecies_hyb.edits_proposed.tsv
bash ${PIPE}/run_hybrid_pipeline.sh ${CFG} --start-from 6a

# 5. when the jobs finish, check the results
cat <OUTPUT_DIR>/references/newSpecies_hyb.validation.txt
less <OUTPUT_DIR>/references/README.txt
```

## Change log (2026-11)
Each edit has a `.pre_*` backup next to the original.

| Change | Files | Default |
|---|---|---|
| Organelle overlap rule | `validate_reference.py`, `09_assemble.sh`, `check_inputs.py`, `run_hybrid_pipeline.sh` | Off unless `ORGANELLE_CONTIGS` is set |
| Sidecar check | `validate_reference.py`, `09_assemble.sh` | Runs when the sidecar exists |
| Unknown classes listed | `make_readme.py`, `count_novel.py` | On |
| `--max-bad-introns` | `gene_select.py`, `04c_gene_select.sh` | 0; output identical to the original on all five step-4c tables |

Step 9 was run after the organelle and sidecar edits. It reproduced the existing reference byte for byte and passed the five sidecar checks. `--max-bad-introns` was tested only through `gene_select.py`, not through the launcher.