# Annotation Outputs Explained
What to expect from the output of the [[05 Annotation]] step and how to interpret them. 

The final table from this step is located at `OUTPUT_DIR/results/combined_annotation/<<SPECIES>>_annotation.tsv`. It has one row per protein, with one group of columns per tool. Each tool's raw output is in `OUTPUT_DIR/results/<<tool>>/`.

## Some General Guidelines
- **An empty cell means "no result", not "no function".** The protein had no hit, or the tool didn't find the feature. It can also mean the step never ran, so check `combine_status.log` if you suspect errors.
- **Annotations suggest similarity.** A hit means that "this protein resembles this other known one", not "it definitely does the same function". Closer matches (high % identity, low E-value) are more suggestive that proteins share a function.
- **E-value:** how many hits this good you'd expect by chance, so an E-value of "5" means you would expect 5 hits as good as the one in question by chance. Smaller values suggest stronger hits (1e-50 very strong, 1e-5 is a reasonable cutoff for considering a decent hit).
- **% identity** is how much of the aligned region is identical to the hit. Above ~40% can suggest that function is shared, 25-40% suggests the proteins belong to the same family, but may diverge in their function.
- **Consider the organism the hit came from.** For example if you are annotating a sea slug, a human protein hit might show low identity whereas the same protein from a snail is likely to show higher identity.

### Potentially Unexpected Behavior
* DIAMOND only checks the **15k longest proteins with no SwissProt hit** for hits against the full UniProt database. We do this to save time and compute, since the full NR results would be redundant with running every protein that doesn't hit. 
* In our pipeline, we run Pfam with **no quality cut-off**, which means this column reports **ALL Pfam hits** with E-value up to 10. We do this because the **InterProScan** results also report Pfam with the standard `--cut_ga` setting for the hmmscan step, which uses a Pfam-curated **gathering threshold**, which consists of a **sequence score** (well the whole protein matches the family) and a **domain score** (how well the individual region matches) to evaluate the strength of the hit. GA is conservation, it buys precision at some cost in sensitivity, thus the better Pfam hits will be reported in the InterProScan results column and the Pfam column will list all hits. 

## Homology searches (DIAMOND)
DIAMOND is a fast *BLAST-like* search of each protein against a database of known proteins. 

Our annotation pipeline uses DIAMOND to test against **three different databases.**

| Columns | Database | Meaning |
|---|---|---|
| `sprot_trembl_*` | SwissProt first, then UniProt (TrEMBL) | Best match in protein databases. `sprot_trembl_source_db` says which. |
| `nr_*` | NCBI NR | Best match among all known proteins. |

Each has `top_hit`, `pident`, `evalue` and `description`. The description includes the species (`OS=` for UniProt, `[brackets]` for NR).

### SwissProt/UniProt (TrEMBL) Databases
[UniProt](https://www.uniprot.org) is a large collection of protein sequences and information about what those proteins do. SwissProt is the expertly curated component of UniProtKB (produced by the UniProt consortium). It contains hundreds of thousands of protein descriptions, including function, domain structure, subcellular location, post-translational modifications and functionally characterized variants. The other main section, TrEMBL, contains information added mainly through automated methods and not yet fully reviewed by experts. 

Our annotation pipeline looks for hits against SwissProt first. The pipeline records every protein that doesn't get a SwissProt hit, then tests the 15,000 longest ones against the full UniProt database. 

### NR Database Results
The "NR" database is a large collection of protein sequences gathered from several sources, including GenBank, RefSeq, and Swiss-Prot. **NR** refers to “**non-redundant**”. In this database, identical protein sequences are combined into one entry, although closely related but non-identical sequences remain separate. Unlike Swiss-Prot, NR is not entirely expert-reviewed: it includes many computationally predicted proteins, so a matching protein’s name or function should be treated as a clue rather than proof.

These results are *similar* to what you might get if you were to BLAST your protein on NCBI using the [BLAST tool](https://blast.ncbi.nlm.nih.gov/Blast.cgi). However, DIAMOND only works on proteins and it is optimized to run quickly and uses a different algorithm than BLAST, so the results will not be the same. DIAMOND has multiple sensitivity settings, and must be run on the highest setting, `ultra-sensitive` to match BLAST's sensitivity.

### DIAMOND Result Guidelines
- **SwissProt hits are generally the most trustworthy.** Because these proteins are manually curated and their functions are known, these might be considered more "useful" annotations, with the caveat that most of them come from well-studied organisms. 
    * Because the pipeline only searches UniProt for the longest 15,000 proteins with no SwissProt hit, a missing UniProt hit means little.
- **NR finds the most hits, but its names are the least reliable.** Many are "hypothetical" or "uncharacterized". Use NR to see that a protein is similar to something, and SwissProt to say what it is.
- **Pay attention to the species in the description.** A distantly related hit might just mean that there are no entries from more closely related organisms. However, if your sample could contain contamination, symbionts, or prey then a distant hit might actually reflect the true organismal origin of the protein. 

## Domains (Pfam, InterProScan)
Protein domains are distinct evolutionary units within proteins. They are often associated with a particular structure or function, such as catalysis or molecular binding. A protein can contain one or several domains, and the same domain can occur in proteins with different overall functions. Identifying a domain therefore provides evidence about a region of a protein, rather than necessarily establishing the function of the entire protein.

[**Pfam**](https://pfam-docs.readthedocs.io/en/latest/pfam-faq.html) is a database of protein families and domains represented by profile hidden Markov models (HMMs)—statistical models built from multiple sequence alignments that capture conserved sequence patterns. Matching a sequence to a Pfam model identifies a region consistent with membership in that family or domain.

[**InterProScan**](https://interpro-documentation.readthedocs.io/en/latest/interproscan.html) is software that searches sequences against predictive models from Pfam and other member databases, linking matches to integrated InterPro annotations where available. Importantly, its results include not only domains but also protein families, repeats, and functional sites; these are distinct annotation types and should not all be interpreted as domains.

Results that may be included in InterProScan:

| Resource or analysis | Main information provided | Notes |
|---|---|---|
| Pfam | Protein families, domains, and repeats identified using profile HMMs | Protein-signature database |
| CDD | Conserved domains and protein families | Protein-signature database |
| CATH-Gene3D | Evolutionary domain classifications informed by protein structure | Protein-signature database |
| SUPERFAMILY | Structural domain superfamilies based on the SCOP classification | Protein-signature database |
| SMART | Modular domains, particularly those involved in signaling and extracellular functions | Protein-signature database |
| PANTHER | Protein families and functionally related subfamilies | Protein-signature database |
| PIRSF | Evolutionary families emphasizing full-length protein relationships | Protein-signature database |
| HAMAP | Expert-curated protein-family models supporting functional annotation | Protein-signature database |
| NCBIFAM | Curated protein-family HMMs, including TIGRFAMs | Protein-signature database |
| SFLD | Enzyme classifications linking sequence features to chemical function | Protein-signature database |
| PRINTS | Protein-family fingerprints comprising combinations of conserved motifs | Protein-signature database |
| PROSITE patterns | Short, characteristic sequence motifs | Separate analysis from PROSITE profiles |
| PROSITE profiles | Conserved sequence profiles identifying families, domains, and functional regions | Separate analysis from PROSITE patterns |
| CATH-FunFam | Functional families within CATH | Listed among InterProScan 6 analyses |
| PIRSR | Conserved functional residues | Listed among InterProScan 6 analyses |
| AntiFam | Potentially spurious predicted proteins | Listed among InterProScan 6 analyses |
| MobiDB-lite | Intrinsically disordered regions | Additional feature prediction |
| COILS | Coiled-coil regions | Additional feature prediction |

*** Domain Annotation Columns
- **`pfam_domains_all_hits`:** every Pfam domain found, up to E-value 10, **including weak chance hits**, as `Name: description` joined by `|`. It shows no scores, so a chance match looks like a real one.
- **`interproscan_hits`:** signatures from many databases (see above) as `Database:ID(description)`. Each database's own quality cutoffs apply, so it is more conservative. It also includes predicted features that are not domains: `MobiDBLite` (disorder) and `Coils` (coiled coils).
- **`interproscan_go_terms`:** Gene Ontology terms mapped from those entries. It is often empty.
- **`prosite_patterns`, `prosite_profiles`:** short conserved motifs and profiles, such as active sites.

If Pfam and InterProScan both show the same domain, that is good evidence that it is a trustworthy annotation. If only the Pfam column shows it, treat it as weak.

## Orthology and function (eggNOG-mapper)
eggNOG groups evolutionarily related proteins into orthologous groups. eggNOG-mapper uses these groups to infer functional annotations for query proteins. **Orthologs** are genes related by speciation, whereas **paralogs** arise through gene duplication. By distinguishing these relationships, eggNOG-mapper can transfer annotations from likely orthologs rather than simply from the most similar sequence. This can improve functional predictions, but does not guarantee identical function: orthologs can diverge, and annotation reliability depends on the available evidence.

| Column | Meaning |
|---|---|
| `eggnog_ogs` | Orthologous groups with the taxonomic level (`@33208\|Metazoa`) |
| `eggnog_preferred_name` | Predicted gene name. Use this for naming. |
| `eggnog_description` | Description of the group. It can read oddly, so don't use it as a name. |
| `eggnog_go_terms` | GO terms, from non-electronic evidence only |
| `eggnog_kegg_ko`, `_pathway`, `_module` | KEGG orthology, pathway and module IDs |
| `eggnog_cog_category` | One-letter functional category (`S` = unknown function) |

eggNOG is the best source for GO and KEGG enrichment analyses. The search covers the whole database with no clade restriction.

## Localization and topology
These analyses use amino-acid sequence to predict **protein targeting signals and membrane organization**, rather than directly measuring a protein’s final cellular location.

- **`signalp_prediction` (SignalP 6):** Predicts an N-terminal signal peptide and its type. `SP` indicates a classical, cleavable secretory signal peptide; in eukaryotes, this supports entry into the secretory pathway, **not necessarily secretion outside the cell or membrane insertion**. `OTHER` means no supported signal-peptide class was predicted—not that the protein necessarily remains in the cytosol. SignalP 6 also distinguishes several prokaryotic signal-peptide classes.

- **`tmhmm_n_transmembrane`, `tmhmm_topology` (DeepTMHMM, despite the column names):** Report the number of predicted transmembrane segments and their arrangement relative to the membrane. DeepTMHMM can predict both α-helical and β-barrel membrane proteins, so confirm how the pipeline summarizes these predictions in the count column. **Do not interpret an empty cell as zero** unless the pipeline explicitly documents that convention; it could instead indicate missing or unprocessed output.

- **`targetp_*_prediction`, `*_cs_position` (TargetP):** Predict N-terminal targeting peptides and their cleavage sites—the positions where targeting sequences are expected to be removed. The non-plant model distinguishes `SP` (secretory signal peptide), `mTP` (mitochondrial transit peptide), and `noTP` (no recognized targeting peptide). The plant model additionally distinguishes `cTP` (chloroplast transit peptide) and `luTP` (thylakoid-lumen targeting peptide). **`noTP` does not establish cytosolic localization**; it means that none of the targeting signals assessed by the model was identified.

How to use them:
- **Use the plant model only for organisms with plastids** (plants, algae, kleptoplastic sea slugs). It is off by default for other animals, and its columns are then empty.
- A signal peptide plus a transmembrane helix suggests a membrane protein. A signal peptide with no helix suggests a secreted protein.
- A signal peptide can be miscalled as a helix, so check proteins with one helix near the N-terminus.
- Proteins missing their start (partial proteins) can't show a signal peptide.

## Completeness (BUSCO)

BUSCO (Benchmarking Universal Single-Copy Orthologs) estimates **gene-content completeness** by searching for conserved genes expected to occur predominantly as single copies within a selected evolutionary lineage. It assesses the transcriptome or predicted protein set as a whole; it does not validate every individual sequence or annotation. In this pipeline, summaries are saved to `results/busco/<lineage>_short_summary.txt`.

| Category | Meaning |
|---|---|
| Complete, single-copy (S) | One match meets the expected score and length criteria for the marker. |
| Complete, duplicated (D) | Multiple complete matches are detected. These may reflect transcript isoforms, assembly redundancy, or genuine gene duplication. |
| Fragmented (F) | A qualifying match is detected, but its aligned length is shorter than expected. |
| Missing (M) | No qualifying match is detected; this does not necessarily mean the gene is biologically absent. |

**Total completeness is C = S + D.** High completeness is desirable, but duplication must be interpreted in context: retaining multiple transcript isoforms can increase D without indicating a poor assembly.

- **Choose an appropriate lineage.** Eukaryota is broader than Metazoa or Mollusca. More specific datasets generally provide a more informative assessment for the corresponding organism, rather than simply being “more demanding.” Scores from different lineage datasets are not directly interchangeable.
- **Off-lineage matches are not proof of contamination.** Matches to a Chlorophyta dataset in an animal transcriptome can arise from conserved genes shared across eukaryotes. Inferring algal prey, symbionts, or contamination requires independent taxonomic evidence.
- **Transcriptome completeness depends on expression.** Missing markers may reflect tissue-, stage-, or condition-specific expression, insufficient sequencing, incomplete assembly, or errors in protein prediction—not necessarily missing genomic genes.

## Worked example
One row from a *Berghia* transcriptome (`Bs_0000008`):

| What the row shows | Reading |
|---|---|
| SwissProt: `TSC1_HUMAN` hamartin, 25.8% identity, E=1e-61 | Strong match despite low identity. Human is distant. |
| NR: hamartin in *Aplysia*, 45.8% identity | A closer relative agrees. |
| eggNOG: preferred name `TSC1`, KEGG `K07206` | Third source agrees. |
| Pfam: `Hamartin`, `ALK_LTK_GRD`, `UQCC3` | Hamartin is real. The other two are weak chance hits. |
| InterProScan: `Pfam:PF04388 (Hamartin)` plus disorder and coiled-coil | Only the real domain appears. |
| SignalP `OTHER`, TargetP `noTP`, no helices | Not secreted, not targeted, not a membrane protein. |

Conclusion: this protein is hamartin (TSC1). Three independent sources agree.

## Checking that nothing is missing
- `combined_annotation/combine_status.log`: which steps ran, how many proteins each covered, and any warnings.
- `combined_annotation/integrity_check.log`: automated checks that each step covered every protein and didn't lose hits. See section 6 of [[Annotating Your Transcriptome on O2]].

A `PARTIAL` tag on the completion email means one of these found a problem. Read them before using the table.