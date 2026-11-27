# UTR Annotation Pipeline: How It Works
This pipeline adds UTRs to an existing genome annotation using bulk RNA-seq and, optionally, single-cell 3' reads. It was built so that 3'-biased scRNA-seq and spatial reads that fall just past the end of an annotated gene are counted for that gene instead of being lost. **The exact true transcript end does not matter**; what matters is that the annotated gene reaches far enough for reads to be assigned to it.

It is general-use and config-driven. You give it a genome, an annotation, and reads, and fill in one config file. Nothing is hard-coded to a species.

Location: `/n/data1/hms/cellbio/allard/lab/pipelines/build_reference/annotate_UTRs`
See also: **UTR Annotation Pipeline: How To Use It** (the companion page).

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
| `<project>.gene_audit.tsv` | Per-gene original and final spans |
| `<project>.transcript_audit.tsv` | Per-transcript audit |
| `<project>.excluded_models.tsv` | Novel candidates that were not kept, with the reason |
| `<project>.candidate_unannotated_regions.tsv` | Extensions dropped as suspect runaways (see below) |
| `<project>.validation_report.txt` | The validator's verdict (**read this first**) |
| `<project>.summary.txt`, `.propose_summary.txt` | Counts |
| `<project>.tx2gene.tsv` | Transcript to gene map |
| `<project>.run_config.sh`, `.samples.tsv`, `.versions.tsv` | Exactly what was run |
| `references/` | Tool-neutral mapping references (see below) |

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
- **Bulk evidence.** Transcripts assembled from the bulk RNA-seq *without* using the annotation ("unguided" assemblies), so a gene end is not pulled toward the annotation. Short reads and long reads are both supported.
- **Single-cell evidence.** Depth from strand-split single-cell alignments, walked outward from each annotated 3' end.

For a 3' end, **both are computed and the longer extension wins** (`end_source` in the audit says which). For a 5' end, only the bulk evidence is used, because single-cell reads are 3'-biased and cannot test 5' ends. 5' extension can be switched off (`EXT_5P_ENABLED="no"`).

## The stages

Stages are numbered, but they do not run in numeric order. The execution order is **0 1 2 3 4 5 14 15 19 16 17 6 7 8 9 10 11 12 13 18**, and each stage waits only for the jobs it needs. Stages marked "per sample" run as Slurm arrays.

| # | Name | What it does |
|---|---|---|
| 0 | preflight | Links the genome to `reference/genome.fa`, indexes it, and **normalizes the annotation** into `reference/reference.gtf` (see below). Adds the organelle contig and genes if requested. |
| 1 | star_index | Builds the STAR index, with splice junctions from `reference.gtf`. Skipped if the index already exists. |
| 2 | align_short | STAR alignment of each short-read sample (per sample) |
| 3 | assemble_short | StringTie, guided by `reference.gtf` (per sample). Used to find **novel models** and for matching. |
| 4 | align_long | minimap2 alignment of long reads (per sample) |
| 5 | assemble_long | `stringtie -L`, guided (per sample) |
| 15 | assemble_unguided | StringTie with no annotation (per short-read sample). **Source of bulk end evidence.** |
| 19 | assemble_unguided_long | The same for long reads |
| 14 | sc_align | STAR alignment of the first `SC_MAX_READS` single-cell read-2 reads (per library). Keeps unique alignments (MAPQ 255) and **splits them by read orientation** into `.fwd.bam` and `.rev.bam`. Also writes a strand QC report and an end-depth profile. |
| 16 | sc_bins | Bins depth in `SC_BIN_BP` windows for each orientation (per library) |
| 17 | sc_scan | **Strand-aware 3' walk** from every reference transcript end, over a grid of depth thresholds. Writes `evidence/sc_ends.tsv`. |
| 6 | merge_match | `stringtie --merge`, `gffcompare`, then `propose_models.py`: matches merged models to the reference and collects end evidence from the unguided assemblies |
| 7, 8 | sqanti_qc, coverage | Optional (`RUN_SQANTI`, `USE_COVERAGE_EVIDENCE`) |
| 9 | apply_policy | **The decision stage.** Decides every end and selects novel models. |
| 10-12 | orf_prep, orf_homology, orf_predict | Only when `CDS_MODE="transdecoder"` |
| 13 | finalize | Writes the final GTFs and audits, then **runs the validator** |
| 18 | references | Writes `final/references/` (see below) |

> I (the author of this page) have read the code for stages 0, 1, 2, 6, 9, 13, 14, 16, 17 and 18. I have **not** read the code for stages 7, 8 and 10-12, and none of the finished runs used them. Check them on a small test before relying on them.

### Stage 0: what normalization does to your annotation
Every later stage reads `reference/reference.gtf`, **not** your original annotation. The normalizer writes gene, transcript, exon and CDS records and keeps only four attributes: `gene_id`, `gene_name`, `transcript_id` and `exon_number`. **Everything else in your annotation (biotypes, notes, custom attributes) is dropped in the pipeline's GTFs.** UTR features in the input are ignored and re-derived from exons and CDS.

It skips (and lists in `reference/normalize_report.txt.skipped.tsv`) any transcript that:
- is on a contig that is not in the FASTA
- has no strand
- has invalid exons
- extends past the contig end

A CDS that is inconsistent with its exons is dropped, and the transcript is kept without it. Check the skipped list after stage 0, and treat a long list as a sign the annotation and genome do not match.

### Stage 9: how an end is decided
For each reference transcript, each end goes through these steps:
1. **Evidence.** Collect the proposed end from the unguided assemblies and, for 3' ends, from the single-cell scan. The proposed end must be supported by at least `EXT_MIN_ASSEMBLIES` assemblies (default 2). Independent evidence (a long-read assembly, CAGE, or polyA sites) can be accepted on its own (`EXT_ACCEPT_INDEPENDENT_END_EVIDENCE`).
2. **Bound.** Stop the extension at the nearest limit:
   - `stop_at_gene` (the default): stop before the next gene, leaving `EXT_GENE_BUFFER_BP` (50) bases.
   - **Opposite-strand genes:** stop at the midpoint between the two genes, or at the other gene's edge if they already overlap. Nothing may make an opposite-strand overlap bigger.
   - The contig edge.
3. **Cap.** Never extend more than `EXT_CAP_3P_BP` (10,000) at the 3' end, or `EXT_CAP_5P_BP` at the 5' end (0 means no 5' extension is allowed).
4. **Neighbouring extensions.** If two facing genes would extend into each other, the later one is trimmed (`trimmed_for_neighbor_extension`).
5. **Suspect runaways.** If a final extension is at least `EXT_SUSPECT_MIN_BP` (9,950) and **no neighbouring gene cut it**, the pipeline treats it as unannotated transcribed sequence rather than a UTR. By default (`EXT_SUSPECT_ACTION="drop"`) the end is left where it was and the region is listed in `candidate_unannotated_regions.tsv`. With `EXT_SUSPECT_FALLBACK="yes"` a dropped end falls back to the other evidence source if that gives a shorter, believable extension.

The result of each end is in `end_audit.tsv`. Columns include `original_coord`, `proposed_coord`, `final_coord`, `bound_rule_applied`, `truncated_by`, `decision`, `flags`, `bulk_ext_bp`, `scan_ext_bp` and `end_source`.

Values you will see in `decision` include `extend`, `no_extension_proposed`, `no_assembly_support`, `extension_not_supported`, `five_prime_extension_disabled`, `organelle_contig_not_extended` and `frozen_outside_scope`. Values in `truncated_by` include `gene_bound`, `neighbor_extension` and `contig_edge`.

> **An `extend` decision with `final_coord` equal to `original_coord` is normal.** It means evidence existed but a neighbouring gene bounded the extension to zero (`truncated_by = gene_bound`). In the Elysia and priCar2 runs this was a few hundred ends.

### Novel models
Assembled transcripts that do not match any reference gene can become new genes (`<ID_PREFIX>_G…`). They need `NOVEL_MIN_ASSEMBLIES` assemblies (default 2; single-exon models need `NOVEL_SE_MIN_ASSEMBLIES`, default 3). Models are excluded, and listed in `excluded_models.tsv` with a reason, when they are:
- single-exon models inside a reference gene
- contained in a reference gene (`CONTAINED_MODEL_POLICY="drop"`)
- unstranded or with invalid exons
- below the assembly minimum
- on an organelle contig

**By default novel models never limit how far a reference gene extends** (`NOVEL_AFFECTS_REF="no"`). Reference extensions that overlap a novel gene are reported as a validator *warning* (`extension_overlaps_novel_gene`), not an error. CDS for novel models comes from TransDecoder (`CDS_MODE="transdecoder"`) or is left empty (`CDS_MODE="reference"`).

### The validator
Stage 13 runs the validator on the combined and novel-only GTFs. Look at `final/<project>.validation_report.txt`. It begins `VALIDATION: PASS` or `FAIL`.

- **Errors** (a run with any is a failure): a reference transcript missing, a reference gene ID or location changed, a reference end shortened, a reference CDS changed, a new ID outside the namespace, new same-strand overlaps after extension (an error under `stop_at_gene`), opposite-strand overlaps that grew, or a reference transcript in the novel-only GTF.
- **Warnings:** `cds_length_not_multiple_of_3` (usually inherited from your input annotation; compare with the input before worrying) and `extension_overlaps_novel_gene`.

### Stage 18: `final/references/`
One **tool-neutral** reference set: the combined GTF filtered to reference genes only (novel models removed, extended UTRs kept), a link to the genome FASTA, a transcript FASTA made with `gffread`, and a tx2gene table. It checks that the transcript FASTA lengths match the GTF exons. `README.txt` in that folder explains the files. It is **not** a Cell Ranger or STAR reference; build those from these files with your own `mkref` or `genomeGenerate` command.

## Strandedness
RNA-seq strandedness cannot be guessed from file names. The sample table needs it for every library (`unstranded`, `rf` or `fr` for short reads). All bulk libraries used so far were labelled `unstranded`, so **strand comes from the single-cell data**, which is why the single-cell scan is split by read orientation. If you do not know your kit, `unstranded` is the safe label, but then bulk evidence alone cannot resolve overlapping genes on opposite strands.

## Optional features

### Organelle genomes (`ORGANELLE_FASTA`, `ORGANELLE_GTF`, `ORGANELLE_CONTIGS`)
Mitochondrial reads are often 3-10% of single-cell data, and are lost if the organelle genome is missing from the assembly or unannotated. Three options (all empty = off):
- `ORGANELLE_FASTA`: contigs to **add** to the genome copy used by the pipeline. Stage 0 writes a combined `reference/genome.fa` (a real file, not a link). Your original genome file is never touched. Stage 0 stops if a contig name already exists.
- `ORGANELLE_GTF`: annotation for those contigs. It is normalized and appended to `reference.gtf`, so the genes appear in the combined GTF and the references as ordinary reference genes, and not in the novel-only GTF.
- `ORGANELLE_CONTIGS`: names of contigs **already in the assembly** that must never be extended and get no novel models. Contigs from `ORGANELLE_FASTA` are included automatically.

On an organelle contig, the decision is `organelle_contig_not_extended` (flag `organelle_contig`), and novel models are excluded (`organelle_contig_novel_excluded`).

### Restricted pass (`EXTEND_ONLY_TRANSCRIPTS`)
Gives the pipeline a file of transcript IDs. Only those transcripts may be extended. All others keep their ends (`frozen_outside_scope`) but still act as **neighbours** that bound the extended ones. It was built to extend only the transcripts a hybrid annotation added, without re-deciding the rest. The companion scripts are `make_extend_list.py` (builds the scope list and a filtered GTF) and `apply_extensions.py` (patches the extensions into the **original** GTF; see the usage page).

## Reusing alignments
Alignments and assemblies depend only on the genome sequence, not the annotation, apart from the splice-junction list in the STAR index. A later run on the same genome can symlink the earlier `assemblies/` and `sc/` folders and start at stage 17. **Anything that changes the genome sequence (a replaced or added contig) invalidates the alignments, and everything must be realigned.** Stage 17 and everything after it must be rerun whenever the annotation changes, because `apply_policy.py` stops if `sc_ends.tsv` was made against a different annotation.

## Validated runs
| Genome | Notes |
|---|---|
| *Prionotus carolinus* priCar1, priCar2 | The original use case. priCar2 chrM was nearly unannotated (only `MT-ND5`), which motivated the organelle options. |
| *Berghia stephanieae* | Includes a case of nested genes, handled by a fix in stages 9, 13 and 18. |
| *Elysia clarki* | 70,120 reference transcripts, 38,499 with a changed end. Rerun with the mitogenome added (36 genes): 70,156 transcripts, still 38,499 changed ends, validation PASS, 0 mito ends changed. |
| priCar2 hybrid annotation, restricted pass | 6,155 transcripts in scope, 2,882 extended (median 252 bp), 0 out-of-scope ends changed, validation PASS |

## Known issues and limits
- **The template comment for `ORGANELLE_GTF` is wrong.** It says the option also works for contigs already in the assembly. The code only **appends**, so on a contig that already has genes (such as a partly annotated chrM) it would add a second, overlapping set. Replacing an existing contig's sequence and annotation is **not implemented**.
- **No organelle detector.** The pipeline does not yet flag high-depth, low-annotation contigs automatically. Check this yourself: compare the share of reads on each small high-depth contig that fall inside annotated genes.
- **The 10 kb cap is a decision.** `SC_SCAN_MAX_BP=10000` with the suspect-drop rule means a tail longer than about 10 kb cannot be extended. It was chosen to avoid runaways. Change it only with the numbers in hand.
- **5' ends** use bulk evidence only and cannot be validated with 3'-biased single-cell data.
- **`n_assemblies` can read 0 on a gene that has assemblies.** This was seen on a priCar2 chrM model and never explained. If a gene shows no assembly support but you can see transcripts, check `propose_models.py`.
- **The attribute loss in stage 0** (above) means pipeline GTFs lack your custom attributes. Use `apply_extensions.py` to patch the original GTF if you need to keep them.
- **Old sjdb.** STAR junctions come from the annotation given to stage 0. Spliced genes added to the annotation afterwards have no junctions in a reused index.
- **Stage 13 with no novel models** works (tested), but the way to switch novel models off (very high assembly minimums) is crude.
- **Scratch is purged.** Large per-run folders are usually symlinks into `/n/scratch`, where files are deleted after about 30 days. Copy anything you want to keep from `final/`, which is on `/n/data1`.
