# Annotation Outputs Explained
What each part of the annotation pipeline tells you, and how much to trust it. For how to run the pipeline, see [[Annotating Your Transcriptome on O2]].

The final table is `OUTPUT_DIR/results/combined_annotation/<SPECIES>_annotation.tsv`. It has one row per protein, with one group of columns per tool. Each tool's raw output is in `OUTPUT_DIR/results/<tool>/`.

## Read this first
- **An empty cell means "no result", not "no function".** The protein had no hit, or the tool didn't find the feature. It can also mean the step never ran, so check `combine_status.log`.
- **Annotations are transferred by similarity.** A hit says "this protein resembles that one", not "it does that". Closer matches (high % identity, low E-value) transfer more reliably.
- **E-value** is the number of hits this good you'd expect by chance. Smaller is stronger (1e-50 is very strong, 1e-5 is borderline).
- **% identity** is how much of the aligned region is identical. Above ~40% the function is usually shared, 25-40% suggests the same family, and below that is weak.

## Homology searches (DIAMOND)
**What it is:** DIAMOND is a fast BLAST-like search that compares each protein against a database of known proteins.

| Columns | Database | What it tells you |
|---|---|---|
| `sprot_trembl_*` | SwissProt first, then UniProt (TrEMBL) | The best match in curated proteins. `sprot_trembl_source_db` says which one. |
| `nr_*` | NCBI NR | The best match in all known proteins. |

**Each has:** `top_hit` (the matching protein), `pident` (% identity), `evalue`, `description`.

**How to use it:**
- **SwissProt hits are the most trustworthy.** Those entries are manually reviewed. UniProt (TrEMBL) is unreviewed, so treat those descriptions with care. UniProt is only searched for the longest 15,000 proteins that had no SwissProt hit, so a missing UniProt hit doesn't mean much.
- **NR finds the most hits, but its names are the least reliable.** Many are "hypothetical protein" or "uncharacterized". Use NR to see that a protein is *similar to something*, and SwissProt to say what it is.
- **NR can pick up the wrong organism.** Check the species in the description, especially if your sample could contain contamination, symbionts or prey.
- Proteins with an NR hit but no SwissProt hit are usually real proteins of unknown function.

## Domains (Pfam, InterProScan)
**What it is:** protein domains are conserved modules. A protein's domains often say more about its function than its full-length match.

- **`pfam_domains_all_hits`**: every Pfam domain hmmscan found, up to E-value 10, **including weak hits**. The column doesn't show scores, so a chance match looks the same as a real one. Use it to browse, and use InterProScan for confidence.
- **`interproscan_hits`**: domains and signatures from several databases (Pfam, SMART, CDD, PANTHER, Gene3D and others). InterProScan applies each database's own quality cutoffs, so its calls are more conservative than the Pfam column.
- **`interproscan_go_terms`**: Gene Ontology terms attached to those domains.
- **`prosite_patterns`, `prosite_profiles`**: short conserved motifs and profiles (for example active sites).

**How to use it:** if Pfam and InterProScan both show a domain, believe it. If only the Pfam column shows it, check the other evidence first.

## Orthology and function (eggNOG-mapper)
**What it is:** eggNOG assigns each protein to an orthologous group, which is a set of genes that descended from one ancestral gene. Function is transferred from orthologs, which is usually more precise than from any similar protein.

| Column | Meaning |
|---|---|
| `eggnog_ogs` | Orthologous groups, with the taxonomic level they apply to |
| `eggnog_description`, `eggnog_preferred_name` | Predicted function and gene name |
| `eggnog_go_terms` | Gene Ontology terms (non-electronic evidence only: electronic annotations are excluded) |
| `eggnog_kegg_ko`, `eggnog_kegg_pathway`, `eggnog_kegg_module` | KEGG orthology, pathway and module IDs |
| `eggnog_cog_category` | COG functional category (a single letter, such as `E` for amino acid metabolism) |

**How to use it:** eggNOG gives the most useful functional annotation for enrichment analyses (GO, KEGG). The default search is unrestricted (the whole database). Names like `-` mean no gene name was assigned.

## Localization and topology
**What it is:** these predict where a protein goes, based on its sequence alone.

- **`signalp_prediction`** (SignalP 6): `SP` and its variants mean a **signal peptide**, so the protein is probably secreted or goes to the membrane. `OTHER` means none was found.
- **`tmhmm_n_transmembrane`, `tmhmm_topology`** (DeepTMHMM): the number of **transmembrane helices** and which parts face which side of the membrane. Despite the column name, the tool is DeepTMHMM.
- **`targetp_nonplant_prediction`, `targetp_plant_prediction`** (TargetP): predicted targeting signal. Non-plant: `SP` (secretory), `mTP` (mitochondrial), `OTHER`. Plant mode adds `cTP` (chloroplast) and `luTP` (thylakoid lumen). The `*_cs_position` columns give the predicted cleavage site.

**How to use it:**
- **Use the plant model only for organisms with plastids** (plants, algae, or kleptoplastic sea slugs). In other animals, ignore the plant columns.
- **A signal peptide plus a transmembrane helix** points to a membrane protein. A signal peptide with no transmembrane helix points to a secreted protein.
- **A signal peptide can be misread as a transmembrane helix.** Check proteins with exactly one predicted helix near the N-terminus.
- These are predictions from sequence only. Partial proteins (missing their start) can't show a signal peptide.

## Completeness (BUSCO)
**What it is:** BUSCO asks whether your transcriptome contains genes that nearly every member of a lineage has, and reports the fraction found. It is a quality measure for the assembly, not a protein annotation. Results are in `results/busco/<lineage>_short_summary.txt`.

| Category | Meaning |
|---|---|
| Complete (single-copy) | Found once. This is the number you want to be high. |
| Complete (duplicated) | Found more than once. A transcriptome keeps isoforms, so this is often high and is not a problem on its own. |
| Fragmented | Only part was found. |
| Missing | Not found. |

**How to use it:**
- The number depends on the lineage you choose. Eukaryota is the broadest. Metazoa and Mollusca are more specific and more demanding.
- **Expect low scores for lineages that don't match your organism.** For example, a Chlorophyta score in an animal is meaningful only if you expect algal sequences from prey or symbionts.
- Low completeness can reflect tissue sampling, because genes not expressed in your tissue are missing.

## Checking that nothing is missing
Two files tell you whether the annotation itself is complete:
- `combined_annotation/combine_status.log`: which steps ran, how many proteins each covered, and any warnings.
- `combined_annotation/integrity_check.log`: automated checks that each step covered every protein and didn't lose hits. See [[Annotating Your Transcriptome on O2]] section 6.

A `PARTIAL` tag on the completion email means one of these found a problem. Read them before using the table.