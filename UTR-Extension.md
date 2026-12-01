## UTR Annotation Pipeline: How It Works
This pipeline adds UTRs to an existing genome annotation using bulk RNA-seq and, optionally, single-cell 3' reads. It exists so that 3'-biased scRNA-seq and spatial reads that fall just past the end of an annotated gene are counted for that gene instead of being lost. **The exact true transcript end does not matter**; what matters is that the annotated gene reaches far enough for reads to be assigned to it.

It is general-use and config-driven. You give it a genome, an annotation, and reads, and fill in one config file. Nothing is hard-coded to a species.

Location: `/n/data1/hms/cellbio/allard/lab/pipelines/build_reference/annotate_UTRs`
Companion page: **UTR Annotation Pipeline: How To Use It**.

> **Stage numbers changed.** Stages are now numbered in run order (see the table below). Older notes, checklist entries and logs from runs before the renumbering use the old numbers (for example the old stage 9 `apply_policy` is now stage 14, and the old stage 17 `sc_scan` is now stage 10). Configs need the line `STAGE_NUMBERING="v2"`; the launcher refuses any config without it.

## What goes in and what comes out

**In:**
- a genome FASTA (uncompressed)
- an annotation (GTF or GFF3; CDS records are needed if you want UTR features)
- bulk RNA-seq (short reads, long reads, or both)
- optional: single-cell read 2 FASTQs, used for 3' evidence
- optional: CAGE or polyA site BED files, an organelle genome

**Out** (in `<OUTPUT_DIR>/final/`):

| File | What it is |
|---|---|
| `<project>.combined.gtf` | Reference genes with extended ends, plus novel models |
| `<project>.novel_only.gtf` | Novel models only. Contains no reference transcript. |
| `<project>.end_audit.tsv` | One row per transcript end: the evidence, the bound that applied, and the decision |
| `<project>.gene_audit.tsv`, `.transcript_audit.tsv` | Per-gene and per-transcript audits |
| `<project>.excluded_models.tsv` | Novel candidates that were not kept, with the reason |
| `<project>.candidate_unannotated_regions.tsv` | Extensions dropped as suspect runaways (see below) |
| `<project>.validation_report.txt` | The validator's verdict (**read this first**) |
| `<project>.rna_check.tsv` | Input RNA check verdict for each short-read library (see Input RNA check) |
| `<project>.summary.txt`, `.propose_summary.txt` | Counts |
| `<project>.tx2gene.tsv` | Transcript to gene map |
| `<project>.run_config.sh`, `.samples.tsv`, `.versions.tsv` | Exactly what was run |
| `references/` | Tool-neutral mapping references (stage 19) |

**The guarantees** (checked by the validator, not just intended):
- Every reference transcript keeps its ID, gene ID, location, and CDS. Only the outer ends can change.
- Reference ends are only ever extended, never shortened (`ALLOW_END_SHORTENING="no"` by default).
- New IDs live in their own namespace: `<ID_PREFIX>_G0000001` / `<ID_PREFIX>_T0000001`.
- Extensions do not create new same-strand gene overlaps, and do not enlarge opposite-strand overlaps.

## The big picture

```less
reads ──► align to genome ──► assemble transcripts ──► merge + match to the reference
                                                              │
single-cell R2 ──► align ──► depth bins ──► 3' walk ──────────┤
                                                              ▼
                                       decide every end (bounds, caps, evidence)
                                                              ▼
                                  finalize + validate ──► final/ ──► references/
```

There are two kinds of evidence for where a transcript ends:
- **Bulk evidence.** Transcripts assembled from the bulk RNA-seq *without* the annotation ("unguided" assemblies), so a gene end is not pulled toward the annotation. Short and long reads are both supported.
- **Single-cell evidence.** Depth from strand-split single-cell alignments, walked outward from each annotated 3' end.

For a 3' end, **both are computed and the longer extension wins** (`end_source` in the audit says which). For a 5' end only bulk evidence is used, because single-cell reads are 3'-biased and cannot test 5' ends. 5' extension can be switched off (`EXT_5P_ENABLED="no"`).

## The stages
Stages are numbered in run order, and each waits only for the jobs it needs. Stages marked "per sample" run as Slurm arrays. `--start-from N` submits every stage numbered N or higher.

| # | Name | Waits for | What it does |
|---|---|---|---|
| 0 | preflight | | Links (or builds) `reference/genome.fa`, indexes it, and **normalizes the annotation** into `reference/reference.gtf`. Adds the organelle contig and genes if requested. |
| 1 | star_index | 0 | STAR index, with splice junctions from `reference.gtf`. Skipped if the index exists. |
| 2 | align_short | 0, 1 | STAR alignment of each short-read sample (per sample). First runs the **input RNA check**: a library that does not look like RNA is skipped (see Input RNA check). |
| 3 | assemble_short | 2 | StringTie guided by `reference.gtf` (per sample). Used for novel models and matching. Skipped for libraries the RNA check skipped. |
| 4 | align_long | 0 | minimap2 alignment of long reads (per sample) |
| 5 | assemble_long | 0, 4 | `stringtie -L`, guided (per sample) |
| 6 | sc_align | 1 | STAR alignment of the first `SC_MAX_READS` single-cell read-2 reads (per library). Keeps unique alignments (MAPQ 255) and **splits them by read orientation** into `.fwd.bam` and `.rev.bam`. Also writes a strand QC report and an end-depth profile. |
| 7 | assemble_unguided | 2 | StringTie with no annotation (per short-read sample). **Source of bulk end evidence.** Skipped for libraries the RNA check skipped. |
| 8 | assemble_unguided_long | 4 | The same for long reads |
| 9 | sc_bins | 6 | Bins depth in `SC_BIN_BP` windows for each orientation (per library) |
| 10 | sc_scan | 9 | **Strand-aware 3' walk** from every reference transcript end, over a grid of depth thresholds. Writes `evidence/sc_ends.tsv`. |
| 11 | merge_match | 0, 3, 5, 7, 8 | `stringtie --merge`, `gffcompare`, then `propose_models.py`: matches merged models to the reference and collects end evidence from the unguided assemblies. Libraries skipped by the RNA check are left out. |
| 12 | sqanti_qc | 11 | Optional (`RUN_SQANTI`). QC only. |
| 13 | coverage | 11 | Optional (`USE_COVERAGE_EVIDENCE`), per short-read sample. Libraries skipped by the RNA check are not processed. |
| 14 | apply_policy | 10, 11, 13 | **The decision stage.** Decides every end and selects novel models. |
| 15-17 | orf_prep, orf_homology, orf_predict | 14 | Only when `CDS_MODE="transdecoder"` (16 only with `PFAM_DB`) |
| 18 | finalize | 14, 17 | Writes the final GTFs and audits, then **runs the validator**. Also writes `rna_check.tsv`. |
| 19 | references | 18 | Writes `final/references/` (`MAKE_REFERENCES="yes"`) |

Stages 12, 13 and 15-17 are optional. Their code has been read only at the script-header level, and no finished run used SQANTI or hmmscan. The dependency wiring was checked with stub files, but the real commands have not been exercised. Test them on a small case before relying on them.

### Stage 0: what normalization does to your annotation
Every later stage reads `reference/reference.gtf`, **not** your original annotation. The normalizer writes gene, transcript, exon and CDS records and keeps only four attributes: `gene_id`, `gene_name`, `transcript_id` and `exon_number`. **Everything else in your annotation (biotypes, notes, custom attributes) is dropped in the pipeline's GTFs.** UTR features in the input are ignored and re-derived from exons and CDS.

It skips (and lists in `reference/normalize_report.txt.skipped.tsv`) any transcript that:
- is on a contig that is not in the FASTA
- has no strand
- has invalid exons
- extends past the contig end

A CDS that is inconsistent with its exons is dropped, and the transcript is kept without it. Check the skipped list after stage 0; a long list means the annotation and genome do not match.

### Stage 14: how an end is decided
For each reference transcript, each end goes through these steps:
1. **Evidence.** Collect the proposed end from the unguided assemblies and, for 3' ends, from the single-cell scan. At least `EXT_MIN_ASSEMBLIES` assemblies must support it. Independent evidence (a long-read assembly, CAGE, or polyA sites) can be accepted on its own (`EXT_ACCEPT_INDEPENDENT_END_EVIDENCE`).
2. **Bound.** Stop the extension at the nearest limit:
   - `stop_at_gene`: stop before the next gene, leaving `EXT_GENE_BUFFER_BP` bases.
   - **Opposite-strand genes:** stop at the midpoint between the two genes, or at the other gene's edge if they already overlap. Nothing may make an opposite-strand overlap bigger.
   - The contig edge.
3. **Cap.** Never extend more than `EXT_CAP_3P_BP` at the 3' end or `EXT_CAP_5P_BP` at the 5' end.
4. **Neighbouring extensions.** If two facing genes would extend into each other, the later one is trimmed (`trimmed_for_neighbor_extension`).
5. **Suspect runaways.** If a final extension is at least `EXT_SUSPECT_MIN_BP` and **no neighbouring gene cut it**, it is treated as unannotated transcribed sequence rather than a UTR. By default (`EXT_SUSPECT_ACTION="drop"`) the end stays where it was and the region is listed in `candidate_unannotated_regions.tsv`. With `EXT_SUSPECT_FALLBACK="yes"` a dropped end falls back to the other evidence source if that gives a shorter, believable extension.

Each end's result is in `end_audit.tsv`. Columns include `original_coord`, `proposed_coord`, `final_coord`, `bound_rule_applied`, `truncated_by`, `decision` (column 22), `flags`, `bulk_ext_bp`, `scan_ext_bp` and `end_source`.

Values of `decision` seen so far: `extend`, `no_extension_proposed`, `no_assembly_support`, `extension_not_supported`, `five_prime_extension_disabled`, `organelle_contig_not_extended` and `frozen_outside_scope`. Values of `truncated_by` seen: `gene_bound`, `neighbor_extension`, `contig_edge`.

> **An `extend` decision with `final_coord` equal to `original_coord` is normal.** Evidence existed, but a neighbouring gene bounded the extension to zero (`truncated_by = gene_bound`).

### Novel models
Assembled transcripts that match no reference gene can become new genes (`<ID_PREFIX>_G…`). They need `NOVEL_MIN_ASSEMBLIES` assemblies (single-exon models need `NOVEL_SE_MIN_ASSEMBLIES`). Models are excluded, and listed in `excluded_models.tsv` with a reason, when they are:
- single-exon models inside a reference gene
- contained in a reference gene (`CONTAINED_MODEL_POLICY="drop"`)
- unstranded or with invalid exons
- below the assembly minimum
- on an organelle contig

**By default novel models never limit how far a reference gene extends** (`NOVEL_AFFECTS_REF="no"`). Reference extensions that overlap a novel gene give a validator *warning* (`extension_overlaps_novel_gene`), not an error. CDS for novel models comes from TransDecoder (`CDS_MODE="transdecoder"`) or is left empty (`CDS_MODE="reference"`).

### The validator
Stage 18 runs the validator on the combined and novel-only GTFs. Read `final/<project>.validation_report.txt`; it begins `VALIDATION: PASS` or `FAIL`.
- **Errors** (any one fails the run): a reference transcript missing, a reference gene ID or location changed, a reference end shortened, a reference CDS changed, a new ID outside the namespace, new same-strand overlaps after extension (an error under `stop_at_gene`), opposite-strand overlaps that grew, or a reference transcript in the novel-only GTF.
- **Warnings:** `cds_length_not_multiple_of_3` (so far always inherited from the input annotation: compare with the previous run before worrying) and `extension_overlaps_novel_gene`.

### Stage 19: `final/references/`
One **tool-neutral** reference set: the combined GTF filtered to reference genes only (novel models removed, extended UTRs kept), a link to the genome FASTA, a transcript FASTA made with `gffread`, and a tx2gene table. Stage 19 checks that the transcript FASTA lengths match the GTF exons. `README.txt` in that folder lists which tool takes which file. **That README itself says no mapping tool has been verified on these files**, and that Cell Ranger's handling of reads overlapping two genes, and whether `mkref` accepts the UTR lines, are unverified. It is not a Cell Ranger or STAR reference; build those from these files with your own `mkref` or `genomeGenerate` command.

## Strandedness
RNA-seq strandedness cannot be guessed from file names. The sample table needs it for every library (`unstranded`, `rf` or `fr` for short reads). In the Elysia run every bulk library was labelled `unstranded`, so **strand there comes from the single-cell data**, which is why the scan is split by read orientation. Berghia has stranded bulk libraries (`rf`), for example SRR12072212 and SRR12072213. If you do not know your kit, `unstranded` is the safe label, but then bulk evidence alone cannot resolve overlapping genes on opposite strands.

## Input RNA check (stage 2)
Before aligning a short-read library in full, stage 2 aligns its first `RNA_CHECK_READS` (1,000,000) reads and counts the splices STAR finds per input read. Real RNA-seq is spliced and DNA is not. A library below `RNA_MIN_SPLICES_PER_READ` (0.02) is **skipped**: it gets no full alignment, no assembly and no coverage, and it is left out of the merge. The verdict for every library is in `final/<project>.rna_check.tsv`.

`RNA_CHECK` takes `skip` (leave the library out of the run), `warn` (record the verdict but keep the library) or `off`. The template sets `skip`. If a config does not set it, the check is off, so configs written before the check existed behave as before.

**Why it exists.** One of the 37 Elysia bulk libraries (SRR25020525) was DNA-seq. Full alignments gave 0.0056 splices per read for it, against 0.081 for the lowest real RNA library and 0.14-0.71 for the rest. The 1,000,000-read check reproduces those values (DNA 0.0058). In a test, the check took about 45 s on an RNA library, and the whole job for the skipped DNA library took about 1 minute.

**What it does not cover:** libraries supplied as a BAM, long reads, single-cell libraries, RNA from the wrong species, and rRNA-dominated libraries. The 0.02 threshold rests on one DNA library from one species. A genome with very few introns could fall below it; this has not been tested. If a real library is skipped, set `RNA_CHECK="warn"` or lower `RNA_MIN_SPLICES_PER_READ`.

## Template defaults versus the Elysia run
The template's defaults are conservative starting points. The Elysia run set these differently (the other runs' configs were not checked for this table):

| Setting | Template default | Elysia run |
|---|---|---|
| `EXT_CAP_MODE`, `EXT_CAP_3P_BP` | `none`, 0 (no cap) | `fixed`, 10000 |
| `EXT_GENE_BUFFER_BP` | 0 | 50 |
| `USE_COVERAGE_EVIDENCE` | `yes` | `no` |
| `CDS_MODE` | `transdecoder` | `reference` |
| `STAR_SJDB_OVERHANG` | 100 | 149 (read length minus 1) |
| `EXT_SUSPECT_FALLBACK` | `no` | `yes` |
| `S##_` resources | generous (for example S01 64G) | sized down from the resource report |

## Optional features

### Organelle genomes (`ORGANELLE_FASTA`, `ORGANELLE_GTF`, `ORGANELLE_CONTIGS`)
Mitochondrial reads were 3-9% of single-cell alignment records in Elysia, and are lost if the organelle genome is missing from the assembly or unannotated. Three options (all empty = off):
- `ORGANELLE_FASTA`: contigs to **add** to the genome copy used by the pipeline. Stage 0 writes a combined `reference/genome.fa` (a real file, not a link). Your original genome file is never touched. Stage 0 stops if a contig name already exists.
- `ORGANELLE_GTF`: annotation for those contigs. It is normalized and appended to `reference.gtf`, so the genes appear in the combined GTF and the references as ordinary reference genes, and not in the novel-only GTF.
- `ORGANELLE_CONTIGS`: names of contigs **already in the assembly** that must never be extended and get no novel models. Contigs from `ORGANELLE_FASTA` are included automatically.

On an organelle contig, the decision is `organelle_contig_not_extended` (flag `organelle_contig`), and novel models are excluded (`organelle_contig_novel_excluded`).

### Restricted pass (`EXTEND_ONLY_TRANSCRIPTS`)
A file of transcript IDs. Only those transcripts may be extended. All others keep their ends (`frozen_outside_scope`) but still act as **neighbours** that bound the extended ones. Use it to extend only a chosen subset (for example the transcripts a newer annotation added) without re-deciding the rest. The repository's toy tests cover it; results of real runs are not reported on this page. Helper scripts: `make_extend_list.py` (builds the scope list and a filtered GTF) and `apply_extensions.py` (patches the extensions into the **original** GTF). See the usage page, recipe D.

## Reusing alignments
Alignments and assemblies depend only on the genome sequence, not on the annotation (except the splice-junction list in the STAR index). A later run on the same genome can symlink the earlier per-sample `assemblies/` and `sc/` folders and start at stage 10. **Anything that changes the genome sequence (a replaced or added contig) invalidates the alignments, and everything must be realigned.** Stage 10 and everything after it must be rerun whenever the annotation changes, because stage 14 stops if `sc_ends.tsv` was made against a different annotation.

## Runs so far
| Genome | Notes |
|---|---|
| *Prionotus carolinus* priCar1 | The original use case. |
| *Berghia stephanieae* | Includes nested genes, handled by a fix in the decision, finalize and references stages. |
| *Elysia clarki* | 70,120 reference transcripts, 38,499 (55%) with a changed end. Rerun with the mitogenome added (36 genes, absent from the assembly): 70,156 transcripts, still 38,499 changed ends, validation PASS, 0 mito ends changed. One of its 37 bulk libraries (SRR25020525) was DNA-seq; the input RNA check skips it. |

"Validated" means the pipeline's own validator passed. No mapping tool has yet been run on the Elysia references.

## Known issues and limits
- **Replacing an existing organelle contig is not implemented.** The options only append. On a contig that already has genes (such as a partly annotated chrM) `ORGANELLE_GTF` would add a second, overlapping set. Use `ORGANELLE_CONTIGS` to stop extension and annotate it outside the pipeline.
- **No organelle detector.** The pipeline does not flag high-depth, low-annotation contigs. Check yourself: compare the share of reads on each small high-depth contig that fall inside annotated genes.
- **The 10 kb cap is a decision.** With `SC_SCAN_MAX_BP=10000` and the suspect-drop rule, tails longer than about 10 kb cannot be extended. Change it only with numbers in hand.
- **5' ends** use bulk evidence only and cannot be validated with 3'-biased single-cell data.
- **`n_assemblies` can read 0 on a gene that has assemblies.** Seen once on an organelle-contig model and never explained.
- **Attribute loss in stage 0** (above). Use `apply_extensions.py` to patch your original GTF if you need to keep custom attributes.
- **STAR junctions** come from the annotation given to stage 0. Spliced genes added later have no junctions in a reused index.
- **Switching novel models off** (very high assembly minimums, for example 1000000) is crude. It worked in a real restricted-pass run, including stage 18.
- **Input RNA check gaps.** It does not cover BAM input, long reads, single-cell libraries, wrong-species RNA or rRNA-dominated libraries (see Input RNA check).
- **Skipped samples have no coverage file.** `RNA_CHECK="skip"` together with `USE_COVERAGE_EVIDENCE="yes"` has not been tested.
- **Stale check rows.** If you remove a sample and rerun in the same `OUTPUT_DIR`, its old row can stay in `manifest/rna_check/`.
- **Scratch is purged.** `alignments/` and `sc/` are usually symlinks into `/n/scratch`, where files are deleted after about 30 days. Copy anything you want to keep from `final/`, which is on `/n/data1`.