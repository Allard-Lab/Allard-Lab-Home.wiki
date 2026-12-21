# Building a transcript-to-gene table: design notes and benchmarks

> [!WARNING]
> Work in progress. Methods, defaults, and results are being decided and will change.

## The problem

kallisto and Salmon quantify **transcripts**. To compare **genes** (for DESeq2, or for any gene-level plot), the transcripts of each gene have to be added up. That needs a table saying which gene each transcript belongs to: the **transcript-to-gene table (t2g)**.

For a reference with an existing annotation, the table comes from the annotation. For a **de novo transcriptome** there is no gene annotation, so the grouping has to be built. That choice affects every downstream gene-level result, so we tested the options instead of picking one by habit.

## Where the table fits

1. Quantify with kallisto or Salmon. This step does not use the t2g.
2. **Build the t2g** (this page), once per transcriptome.
3. Import into R. Supplying the t2g gives gene-level counts. Leaving it out gives transcript-level counts, with a warning.

The t2g is separate from quantification on purpose: you can change the grouping and re-import without re-running kallisto or Salmon.

## Methods compared

| Method | Needs | How it groups | Main risk |
| --- | --- | --- | --- |
| `genome` | Same-species genome + GTF | Aligns transcripts to the genome and assigns each to the annotated gene it overlaps | Misses novel loci; fails with a different species' genome |
| `cdhit` | Transcriptome only | Clusters by sequence similarity | Merges paralogs, splits divergent isoforms |
| `trinity` | Trinity assembly | Reads the gene from the header (`..._c0_g1_i3` is gene `..._c0_g1`) | Depends on Trinity's own clustering |
| `table` | A table from another tool | Validates and reformats it | Only as good as the source |

We chose **not** to parse EvidentialGene headers for grouping.

## Test data

(datasets, species, whether a genome exists, number of transcripts, number of samples)

## How we measured the methods

(the metrics table: gene counts, singletons, precision/recall against the genome grouping, merged clusters, split genes, downstream DESeq2 effect)

## CD-HIT-EST settings

(identity, coverage, local vs. global; results table and plot)

## Results

(tables and figures)

## What we chose, and why

(defaults, with the evidence for each)

## How to run it

(commands, inputs, outputs, how to read the report)

## Decision log

| Decision | Options considered | Reason | Status |
| --- | --- | --- | --- |
| The t2g is built separately from quantification | Built inside the launchers; separate step | Quantification never uses it, and a separate step lets you change the grouping without re-running | Decided |
| Gene-level import only when the user supplies a t2g | Auto-detect a file; require an explicit path | Explicit is clearer, and the user has to know which grouping was used | Decided |
| Transcript-level import allowed, with a warning | Not supported; supported | Some users only need transcripts | Decided |
| Output names say `gene` or `transcript` | One name for both | Prevents mistaking one for the other | Decided |
| Genome mode for same-species genome | Align with GMAP; align with minimap2 | We already use GMAP (confirm) | Open |
| Header parsing is not the default for EvidentialGene | Parse headers; cluster | Not trusted as a grouping | Decided |
| Trinity header parsing is an option | Offer; omit | Mechanically reliable; quality is benchmarked | Decided |
| CD-HIT-EST is an option, with settings compared | Fixed settings; sweep | Show the trade-offs | Decided |
| No-genome default method | CD-HIT-EST; Trinity headers; Corset | Chosen after benchmarking | Open |
| Unassigned transcripts | Own gene ID, flagged; dropped | Dropping silently discards reads | Open |