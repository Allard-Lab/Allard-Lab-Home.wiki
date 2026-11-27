This page explains how the Hybrid Genome-Txm Assembly Pipeline works. If you are looking for how to run it, go to [[Running the Hybrid Genome-Txm Pipeline]] page. 

## Hybrid Reference Pipeline: How It Works
This pipeline builds a **hybrid reference** (genome FASTA + GTF) for single-cell RNA-seq in organisms whose annotation is incomplete. In a non-model organism, genes are often fragmented, 3' UTRs are cut short, and some real genes are missing. A 3' single-cell library then loses reads, because the reads land outside any annotated feature.

The pipeline uses a **de novo transcriptome**, **bulk RNA-seq** and (optionally) **single-cell reads** to find what the annotation is missing, and adds it. Every addition is labeled, so you can always separate original annotation from added features.

**It does not replace the base annotation.** Original gene IDs are kept. The pipeline adds transcripts, genes and contigs, widens a gene's row when isoforms are added, and logs every change.

It sits between two runs of the UTR pipeline (`annotate_UTRs`):

```mermaid
flowchart TD
    A["Genome + bulk RNA-seq + single-cell reads"] --> B["UTR pipeline"]
    B --> C["Base annotation GTF"]
    B --> D["Junction files + stranded BAMs"]
    C --> E["HYBRID PIPELINE"]
    D --> E
    F["De novo transcriptome"] --> E
    E --> G["Hybrid reference (genome + GTF)"]
    G --> H["UTR pipeline again"]
    H --> I["cellranger mkref"]
```

In words:

1. The **UTR pipeline** makes the base annotation, the junction files and the stranded single-cell BAMs.
2. The **hybrid pipeline** takes those plus the de novo transcriptome and writes the hybrid reference.
3. The hybrid reference goes through the **UTR pipeline again**, and `cellranger mkref` is built from that output.

The hybrid pipeline reads the UTR pipeline's **output** as its base annotation and re-uses its junction files and single-cell BAMs. The hybrid reference is then usually run through the UTR pipeline again before the index is built.

## What goes in

| Input | Config variable | Notes |
|---|---|---|
| Genome FASTA | `GENOME_FASTA` | Indexed with `samtools faidx` if there is no `.fai` |
| Base annotation (GTF) | `BASE_ANNOTATION` | Normally the UTR pipeline's final GTF |
| De novo transcriptome (nucleotide FASTA) | `TRANSCRIPTOME_FASTA` | Pre-flight reports whether EvidentialGene-style headers are present [VERIFY: whether they are required] |
| Bulk splice junctions | `UTR_RUN_DIR` | Takes `alignments/short/*/*_SJ.out.tab` (STAR) from a finished UTR run |
| Single-cell evidence (optional) | `UTR_RUN_DIR` | Takes `sc/*/*_SJ.out.tab` and stranded BAMs `*.fwd.bam` / `*.rev.bam` with `.bins` |
| Protein hits | `PROTEIN_HITS`, `TRANSCRIPT_PROTEIN_HITS`, `REF_PROTEIN_DB` | Diamond/BLAST tabular (outfmt 6) |
| Contamination inputs | `CONTAM_REFS`, `TRANSCRIPT_NR_HITS`, `TAXDUMP_DIR`, `HOST_TAXID` | Human, mouse and host genomes plus `nr` hits |

Instead of `UTR_RUN_DIR`, you can list the junction files yourself with `BULK_SJ_FILES` and `SC_SJ_FILES`.

> **No single-cell BAMs?** The launcher warns and skips steps 03 and 03b. Later steps that read their tables may then fail, so check the warning.

## The core idea
1. **Map** every de novo transcript to the genome (minimap2).
2. **Classify** each against the base annotation: overlaps a gene's exons, inside an intron, extends a gene, intergenic, or unmapped.
3. **Group** the mapped transcripts into loci, **collapse** the redundant ones, and keep real isoforms.
4. **Test** each candidate with independent evidence: splice junctions in the reads, canonical splice motifs, single-cell read strand, and protein hits.
5. **Propose** edits, and stop for **review**.
6. **Apply** the edits you approved, then **assemble** and **validate** the final reference.

Transcripts that do not map are clustered and added as extra **contigs** after a contamination screen.

## The steps
Each step is a script in `slurm/`. The launcher submits them as Slurm jobs, each with `--dependency=afterok:<previous job>`, so a failed step stops everything after it.

| Step | Script | What it does | Main outputs |
|---|---|---|---|
| 01 | `01_align_transcripts.sh` | Splice-aware alignment of the transcripts to the genome (minimap2, `MINIMAP2_PRESET`) | `align/` |
| 02 | `02_tables.sh` | Per-transcript and per-intron tables, STAR junction support, classification against the base annotation | `*.transcripts.tsv`, `*.introns.tsv`, `*.introns.support.tsv`, `*.classified.tsv` |
| 03 | `03_sc_evidence.sh` | Stranded single-cell R2 evidence (strand and existence) for the classified candidates, calibrated on annotated genes | `*.sc_evidence.tsv` |
| 03b | `03b_sc_calibrate.sh` | Two-dimensional calibration of the single-cell strand call. Finds strand-mixed chimera blocks | `*.sc_evidence2.tsv`, `*.chimera_blocks.tsv` |
| 04 | `04_loci.sh` | Drops strand-mixed transcripts, assigns strand, clusters intergenic candidates into loci, collapses redundancy, merges loci into genes | `*.loci.tsv`, `*.collapse.*.tsv`, `*.gene_loci.tsv`, `*.genes.tsv` |
| 04b | `04b_depth.sh` | Nested-locus depth test and strand-inheritance test, against an intron-depth null from annotated genes | `*.nested_depth.tsv`, `*.inherit_test.tsv` |
| 04c | `04c_gene_select.sh` | **Selects the default de novo gene set** with the junction and strand rules. Writes what it did not apply and why | `*.genes_default.tsv`, `*.gene_transcripts_default.tsv`, `*.genes_not_applied.tsv`, `*.gene_select.summary.txt` |
| 05a | `05a_ref_protein_hits.sh` | Proteins from the base GTF (gffread), then Diamond blastp against SwissProt | `*.ref_protein_hits.outfmt6` |
| 05 | `05_annotate.sh` | For candidates overlapping reference genes: geometry, 3'/5' extension control, fragmented-gene evidence, proposed edits | `*.annot_edits.tsv`, `*.fragment_*.tsv` |
| 05b | `05b_isoforms.sh` | Overhang classes and the final disposition (add / trim / hold) of new isoforms, plus widening-conflict holds | `*.isoform_disposition.tsv` |
| 05c | `05c_edits.sh` | One reviewable table: risk, confidence and a decision for every candidate | `*.edits_proposed.tsv` |
| | | **Review gate (default).** The run stops here | |
| 06a | `06a_utr_junctions.sh` | Junction support for the UTR pipeline's novel models | `*.utr_novel.introns.support.tsv` |
| 07a | `07a_unmapped_clusters.sh` | Clusters unmapped transcripts (`cd-hit-est`, `CLUSTER_IDENTITY`) and names the clusters from protein hits | `*.unmapped_c95.tsv` |
| 07b | `07b_taxon_class.sh` | **Contamination screen** results turned into taxon classes | `*.taxon_class.tsv` |
| 07 | `07_contigs.sh` | Unmapped clusters become contigs (tier A by default; B and C go to low-confidence files). Mapped transcripts that failed QC go to their own files | `contigs/` |
| 08 | `08_apply.sh` | **Applies** the edits with `decision = apply`, builds the hybrid GTF, velocity-safe GTF, transcripts FASTA, t2g and sidecar | `reference/` |
| 08b | `08b_utr_merge.sh` | Merges the UTR pipeline's novel models into the hybrid GTF. Writes `<PROJECT>_hybutr.*` next to the step-8 files | `reference/` |
| 09 | `09_assemble.sh` | **Assembles** `references/` (genome plus contigs, GTFs, FASTA, t2g), validates it, writes the README | `references/` |

Steps 01 to 05c are analysis only, and **nothing is applied to any GTF until step 8**. Step 9 uses the `_hybutr` files if step 8b produced them.

## The rules that decide what gets added
The defaults are below. Each has a config variable (see the usage page).

- **Junction rule (step 4c).** A de novo spliced transcript becomes a gene only if **every intron** has reads in at least `JUNCTION_MIN_LIBS` libraries (default 3, counting bulk and single-cell libraries together), has a **canonical** splice motif, and all introns agree on one motif strand. One failing intron fails the whole transcript.
  - `MAX_BAD_INTRONS` (default 0) can tolerate failing introns. See the warning below.
- **No new same-strand overlaps.** An added gene may not overlap a gene on the same strand. The validator fails any overlap beyond what the base annotation already had.
- **Strand.** Strand comes from an ORF first, then a bulk-supported splice motif, then calibrated single-cell strand. If none resolves it, the gene is `unresolved` and flagged `strand_weak_motif`. FASTA orientation and unsupported introns never set strand.
- **Contamination.** A contig aligning to human or mouse at `CONTAM_MIN_ID` (0.93) or above over at least 80% of its length is removed. Between `CONTAM_WEAK_ID` (0.88) and 0.93 it is kept and flagged `possible_mammalian_contamination`. Removed contigs go to `review/`.
- **Long introns.** Introns over `MAX_INTRON_BP` (50 kb) are flagged `long_intron`.
- **Widening cap.** When added isoforms would widen a gene row and create a new overlap with a neighbour, the pipeline holds the rows whose new exons face that neighbour. Step 5b logs these as widen conflicts.

> **`MAX_BAD_INTRONS` is off by default for a reason.** On priCar2, tolerating one failing intron raised the default gene set from 3,359 to 4,966 genes (+1,607), and the share with an unresolved strand rose from 14% to 36%. Of the 1,607 added genes, 59% were unresolved, because the tolerated intron is often the one carrying the strand motif. Failing introns can also mark a different splice structure and not just a missed read. We haven't checked whether the added genes capture reads, so treat any value above 0 as an experiment, ideally in a separate output directory.

## What gets labeled (`hybrid_class`)
Every added gene or transcript carries a `hybrid_class` attribute in the GTF. Features without it are original reference.

| Class | Level | Meaning | ID pattern |
|---|---|---|---|
| (none) | gene, transcript | Original reference, UTR-extended by the UTR pipeline | original ID |
| `new_isoform` | transcript | New transcript under an existing gene, from de novo evidence | `<gene>-hyb#` |
| `intronic_signal` | transcript | Intronic or pre-mRNA signal under an existing gene | `<gene>-sig#` |
| `utr_model` | transcript | UTR-pipeline model added under an existing gene; replaces our isoform if the intron chain is identical | `<gene>-utr#` |
| `antisense_new_gene` | gene | New gene opposite an existing gene | `PREFIX_A#####` |
| `denovo_intergenic` | gene | New intergenic gene from the transcriptome | `PREFIX_G######` |
| `utr_novel_locus` | gene | New gene from the UTR pipeline's novel loci | `PREFIX_N######` |
| `unmapped_contig` | gene | Unmapped cluster added as a contig, strand from the ORF (tier A only) | `<CONTIG_PREFIX>_...` |
| `unmapped_contig_twin` | gene | Same, strand unknown: one gene per strand | `..._p`, `..._m` |

`PREFIX` is `HYB_ID_PREFIX` (priCar2: `Pc2H`). The **sidecar** (`feature, id, gene_id, class, source, flags`) lists every added feature with its class and source transcript.

`make_readme.py` and `count_novel.py` now print any class they do not recognise, with a generic line, so a new class can't silently disappear from the summaries.

## The two GTFs
- **`annotation.gtf`** has everything.
- **`annotation.velocity_safe.gtf`** leaves out `-sig#` transcripts and the `_p`/`_m` twin contigs, which would double-count reads in velocity analysis.

## Outputs
Final files go in `<OUTPUT_DIR>/references/`, with `PROJECT_NAME` as the prefix:

| File | Contents |
|---|---|
| `.genome.fa`, `.genome.fa.fai` | Genome plus the added contigs |
| `.annotation.gtf`, `.annotation.velocity_safe.gtf` | Full and velocity-safe annotation |
| `.transcripts.fa` | Transcript sequences (`gffread -w`) |
| `.tx2gene.tsv`, `.velocity_safe.tx2gene.tsv` | Transcript-to-gene tables |
| `.validation.txt` | Result of `validate_reference.py` |
| `.gffread_check.txt`, `.gffread_status.txt` | `gffread -E` parse check |
| `README.txt` | Counts by class, taken from the final GTF |
| `review/` | Sidecars, edits applied, merges, UTR-model decisions, contaminant and low-confidence contigs |

The project directory also holds:

| Path | Contents |
|---|---|
| `config.used.sh`, `derived.sh` | The config the last launch used, and the derived settings every step reads |
| `preflight.txt` | Pre-flight report |
| `inputs/` | Junction and BAM lists, `versions.txt` |
| `align/`, `tables/` | Alignments and every intermediate table |
| `reference/` | Step 8 and 8b outputs (before assembly) |
| `contigs/` | Step 7 outputs |
| `contam/` | Contamination screen files |
| `logs/` | One `.out` and one `.err` per step |

## The validator
`scripts/validate_reference.py` runs 15 checks, and step 9 runs it automatically:

- no duplicate gene rows or transcript IDs, and every transcript has exons;
- every exon is on a contig in the `.fai` and inside it;
- no transcript with a mixed chromosome or strand, and every gene span contains its transcripts;
- the FASTA and GTF hold the same transcripts, and exon-sum lengths match the FASTA;
- the t2g file matches the GTF;
- **no same-strand gene overlaps beyond the base annotation**;
- the velocity-safe GTF has no `-sig` or twin transcripts, and nothing missing from the full GTF.

With `--sidecar` it adds five checks: duplicate rows, rows not in the GTF, `gene_id` or class disagreeing with the GTF, and classed features without a row. Step 9 passes the sidecar automatically when `<name>.sidecar.tsv` exists.

## Organelle contigs
Mitochondrial genes can overlap by a few bases (ATP8/ATP6, ND4L/ND4 in vertebrates). Set `ORGANELLE_CONTIGS="chrM"` and `ORGANELLE_MAX_OVERLAP=20`, and the validator allows same-strand overlaps up to 20 bp on those contigs only. Longer overlaps, and all overlaps on other contigs, still fail. Pre-flight checks that each listed contig is in the genome index. With the variables unset, nothing changes.

> **The pipeline does not fix a bad organelle annotation.** Check what fraction of organelle reads falls inside annotated genes before you trust a reference. On priCar2 the base annotation had one mis-lifted two-exon gene on chrM, and most mitochondrial reads fell outside any gene. That model was replaced by hand, and the replacement is not part of this pipeline.

## What the pipeline does not do
- It does not run Cell Ranger, STAR or any quantification. The reference still needs an index build.
- It does not prove that an added feature captures reads. Its evidence is junctions, motifs, strand and protein hits. Only a count on real single-cell data shows what each feature captures.
- It does not annotate tRNAs or the mitochondrial control region.
- Evidence thresholds (`MIN_MAPQ`, `MIN_COV`, `MIN_IDENT`, `JUNCTION_MIN_LIBS` and others) are placeholders until set from your own data.

## Helper scripts outside the launcher
`slurm/10_contam_screen.sh` to `13_lane_census.sh` are stand-alone tools, not launcher steps:

- `10_contam_screen.sh` runs the contamination screen on a finished transcriptome.
- `11_lane_table.sh`, `12_lane_support.sh` and `13_lane_census.sh` trace contamination to sequencing lanes, from kraken2 read-level output.

## Appendix: manual work on priCar2
For priCar2 we went beyond the pipeline's own gene selection: merges of fragmented genes, de novo transcripts with no same-strand gene, single-exon spans of loci found only in a second reference, and a hand-built mitochondrial model. These lived in stand-alone scripts, not pipeline steps, and they depended on a comparison to a second reference and on hand-picked thresholds. They added classes that `make_readme.py` now lists (`protein_guided_new`, `shams_locus_span`, `manual_chrM_annot`, `prot_guided_manual_promotion`).

The in-pipeline route to loci that fail only because of one bad intron is `MAX_BAD_INTRONS`.