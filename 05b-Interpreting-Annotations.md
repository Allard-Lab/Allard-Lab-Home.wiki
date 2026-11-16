# Annotation Outputs Explained
What to expect from the output of the [[05 Annotation]] step and how to interpret them. 

The final table from this step is located at `OUTPUT_DIR/results/combined_annotation/<<SPECIES>>_annotation.tsv`. It has one row per protein, with one group of columns per tool. Each tool's raw output is in `OUTPUT_DIR/results/<<tool>>/`.

## Some General Guidelines
- **An empty cell means "no result", not "no function".** The protein had no hit, or the tool didn't find the feature. It can also mean the step never ran, so check `combine_status.log` if you suspect errors.
- **Annotations suggest similarity.** A hit means that "this protein resembles this other known one", not "it definitely does the same function". Closer matches (high % identity, low E-value) are more suggestive that proteins share a function.
- **E-value:** how many hits this good you'd expect by chance, so an E-value of "5" means you would expect 5 hits as good as the one in question by chance. Smaller values suggest stronger hits (1e-50 very strong, 1e-5 is a reasonable cutoff for considering a decent hit).
- **% identity** is how much of the aligned region is identical to the hit. Above ~40% can suggest that function is shared, 25-40% suggests the proteins belong to the same family, but may diverge in their function.
- **Consider the organism the hit came from.** For example if you are annotating a sea slug, a human protein hit might show low identity whereas the same protein from a snail is likely to show higher identity.

## Homology searches (DIAMOND)
DIAMOND is a fast *BLAST-like* search of each protein against a database of known proteins. 

Our annotation pipeline uses DIAMOND to test against **three different databases.**

| Columns | Database | Meaning |
|---|---|---|
| `sprot_trembl_*` | SwissProt first, then UniProt (TrEMBL) | Best match in protein databases. `sprot_trembl_source_db` says which. |
| `nr_*` | NCBI NR | Best match among all known proteins. |

Each has `top_hit`, `pident`, `evalue` and `description`. The description includes the species (`OS=` for UniProt, `[brackets]` for NR).

### SwissProt/UniProt (TrEMBL)
[UniProt](https://www.uniprot.org) is a large collection of protein sequences and information about what those proteins do. SwissProt is the expertly curated component of UniProtKB (produced by the UniProt consortium). It contains hundreds of thousands of protein descriptions, including function, domain structure, subcellular location, post-translational modifications and functionally characterized variants. The other main section, TrEMBL, contains information added mainly through automated methods and not yet fully reviewed by experts. 

Our annotation pipeline looks for hits against SwissProt first. The pipeline records every protein that doesn't get a SwissProt hit, then tests the 15,000 longest ones against the full UniProt database. 

### NR Results
These results are *similar* to what you might get if you were to BLAST your protein on NCBI using the [BLAST tool](https://blast.ncbi.nlm.nih.gov/Blast.cgi). However, DIAMOND only works on proteins and it is optimized to run quickly and uses a different algorithm than BLAST, so the results will not be the same. DIAMOND has multiple sensitivity settings, and must be run on the highest setting, `ultra-sensitive` to match BLAST's sensitivity.

### DIAMOND Result Guidelines
- **SwissProt hits are generally the most trustworthy.** Because these proteins are manually curated and their functions are known, these might be considered more "useful" annotations, with the caveat that most of them come from well-studied organisms. 
    * Because the pipeline only searches UniProt for the longest 15,000 proteins with no SwissProt hit, a missing UniProt hit means little.
- **NR finds the most hits, but its names are the least reliable.** Many are "hypothetical" or "uncharacterized". Use NR to see that a protein is similar to something, and SwissProt to say what it is.
- **Pay attention to the species in the description.** A distantly related hit might just mean that there are no entries from more closely related organisms. However, if your sample could contain contamination, symbionts, or prey then a distant hit might actually reflect the true organismal origin of the protein. 

## Domains (Pfam, InterProScan)
Domains are conserved modules, and they often say more about function than a whole-protein match.

- **`pfam_domains_all_hits`:** every Pfam domain found, up to E-value 10, **including weak chance hits**, as `Name: description` joined by `|`. It shows no scores, so a chance match looks like a real one.
- **`interproscan_hits`:** signatures from several databases (Pfam, SMART, CDD, PANTHER, Gene3D...) as `Database:ID(description)`. Each database's own quality cutoffs apply, so it is more conservative. It also includes predicted features that are not domains: `MobiDBLite` (disorder) and `Coils` (coiled coils).
- **`interproscan_go_terms`:** Gene Ontology terms mapped from those entries. It is often empty.
- **`prosite_patterns`, `prosite_profiles`:** short conserved motifs and profiles, such as active sites.

If Pfam and InterProScan both show a domain, believe it. If only the Pfam column shows it, treat it as weak.

## Orthology and function (eggNOG-mapper)
eggNOG places each protein in an orthologous group (genes descended from one ancestral gene) and transfers function from the orthologs. This is usually more precise than from any similar protein.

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
These predict where a protein goes, from sequence alone.

- **`signalp_prediction`** (SignalP 6): `SP` is a **signal peptide**, so the protein is probably secreted or membrane-inserted. `OTHER` means none was found.
- **`tmhmm_n_transmembrane`, `tmhmm_topology`:** the number of **transmembrane helices** and which segments are inside, outside or in the membrane. The tool is DeepTMHMM, despite the column name. An empty cell most likely means no helix was predicted.
- **`targetp_*_prediction`, `*_cs_position`** (TargetP): the targeting signal and its cleavage site. Non-plant model: `SP` (secretory), `mTP` (mitochondrial), `noTP` (no signal). Plant model also gives `cTP` (chloroplast) and `luTP` (thylakoid lumen).

How to use them:
- **Use the plant model only for organisms with plastids** (plants, algae, kleptoplastic sea slugs). It is off by default for other animals, and its columns are then empty.
- A signal peptide plus a transmembrane helix suggests a membrane protein. A signal peptide with no helix suggests a secreted protein.
- A signal peptide can be miscalled as a helix, so check proteins with one helix near the N-terminus.
- Proteins missing their start (partial proteins) can't show a signal peptide.

## Completeness (BUSCO)
BUSCO checks how many genes that nearly every member of a lineage has are present in your transcriptome. It measures the assembly, not individual proteins. Results are in `results/busco/<lineage>_short_summary.txt`.

| Category | Meaning |
|---|---|
| Complete, single-copy | Found once. You want this high. |
| Complete, duplicated | Found more than once. Isoforms often make this high, which is not a problem on its own. |
| Fragmented | Only part found |
| Missing | Not found |

- Eukaryota is the broadest lineage. Metazoa and Mollusca are more specific and more demanding.
- Expect low scores for lineages that don't match your organism, such as Chlorophyta in an animal. A real Chlorophyta signal means algal sequences from prey or symbionts.
- Low completeness can mean your tissue didn't express some genes.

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