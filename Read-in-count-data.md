# Preparing your data: the sample sheet and import

Before any calculations, you need two things: a **sample sheet** that records which samples are in your analysis and what they are, and a **count object in R** that matches that sheet exactly. Our scripts build both and stop if anything disagrees, so a sample can't be silently dropped, misnamed, or put in the wrong order.

## The order of steps

1. **Quantify your reads** (STAR + featureCounts, or kallisto/Salmon). Use one route for all samples in an analysis.
2. **Generate the sample sheet template.** The script lists the samples it finds on disk.
3. **Fill in the template** and save it as `raw_data/sample_sheet.txt`.
4. **Run the import script** for your route. It checks your data against the sheet.

The sheet comes before import because the import scripts use it to decide which samples to load and in what order.

## Before you start

- Work from your **project directory**, the folder that contains `raw_data/` and `sample_sheet_helpers.R`. All paths in the scripts are relative to it.
- `sample_sheet_helpers.R` is shared by every script. It holds the sample-name cleaning rule and the sheet checks, so all scripts treat names the same way. Keep it in the project directory and don't edit it per project.
- Run each script with `source("script_name.R")` or the RStudio Source button, so the whole script runs in order.

## Step 1: Generate the sample sheet template

`make_sample_sheet.R` looks in the `kallisto/` folder for `*_kallisto` directories, cleans their names, and writes a template with one row per sample.

Edit the settings at the top:

```r
base_dir  <- "/Volumes/Cell_Biology/AllardLab/elissa/DESeq_Sept2026"
out_path  <- "raw_data/sample_sheet_TEMPLATE_updated.txt"
overwrite <- FALSE
```

- **`base_dir`** is the folder containing your quantification output.
- **`overwrite`** should stay `FALSE`. The script stops if the template already exists, so a re-run can't wipe out annotations you've entered.
- **STAR-only project?** The script reads sample names from `kallisto/`. Point it at your STAR output instead.

**Sample names are cleaned.** Suffixes such as `_kallisto`, `_salmon`, `_R1_001`, and STAR's `Aligned.sortedByCoord.out.bam` are stripped, so `S12_R1_001_kallisto` becomes `S12`. This is how names match between kallisto, STAR, and the sheet.

**Existing annotations are carried over.** If `raw_data/sample_sheet.txt` (or the older `sample_sheet_nobryo.txt`) exists, the script copies its annotations into the matching rows. It then prints:

- **New samples** that aren't in the old sheet and need annotating.
- **Missing samples** that are in the old sheet but no longer on disk.
- **Samples with blank annotation columns**, which you need to fill in.

## Step 2: Fill in the template

Open the template and fill in one row per sample. Save the finished version as **`raw_data/sample_sheet.txt`**. This is the file all later scripts read.

| SampleName | include | detailed | tissue | timepoint |
| --- | --- | --- | --- | --- |
| S01 | TRUE | focal sample, reporter line | leaf | day0 |
| S02 | TRUE | wild-type control | leaf | day0 |
| S03 | FALSE | failed QC, low RNA yield | leaf | day7 |

| Column | What to enter |
| --- | --- |
| `SampleName` | Leave as generated. It must match the cleaned names from your quantification output. |
| `include` | `TRUE` or `FALSE`. Set `FALSE` to exclude a sample (failed QC, unfinished run). Keep the row: the exclusion stays on record. |
| `detailed`, `tissue`, `timepoint` | Your annotations. The comparison in the calculation pages uses one of these columns (`tissue` by default). |

**Rules for filling it in**
- **One row per biological sample.** Replicates are separate rows with the *same* label in the grouping column (for example, three rows with `leaf`). Use exactly the same spelling and capitalization: `Leaf` and `leaf` count as different groups.
- **Don't leave the grouping column blank** for included samples. The fold-change code stops if it finds blanks.
- **Every sample on disk needs a row.** A sample that's on disk but missing from the sheet is an error. To leave one out deliberately, add it with `include = FALSE`.
- **Keep the file tab-delimited**, with the header row intact. If you edit it in Excel, save as *Text (Tab delimited)*, avoid commas and quotation marks in your annotations (Excel can add quotes that the scripts will read literally), and check that Excel didn't reformat sample names like `1-2` as dates. A text editor or RStudio is safer.
- **Extra columns are fine** (for example `batch` or `donor`) and are read along with the others. But the generator only carries over `detailed`, `tissue`, and `timepoint`, so if you add columns and later regenerate the template, copy them over by hand. The script prints which columns it didn't carry over.

The **order of rows in the sheet is the order of columns** in every count matrix from here on. The generator sorts names alphabetically, so that's the default.

## Step 3: Import your data

Run the import script for your route. Each one:

- reads `raw_data/sample_sheet.txt` (and stops if it's missing),
- compares the samples on disk with the sheet and **stops on any mismatch**,
- loads only the `include = TRUE` samples, in sheet order,
- saves its output to `raw_data/`.

### Transcriptome route: kallisto

`import_kallisto.R` imports each sample's `abundance.h5` with `tximport` and summarizes transcripts to genes.

Edit the settings at the top:

```r
base_dir          <- "/Volumes/Cell_Biology/AllardLab/elissa/DESeq_Sept2026/"
tx2gene_path      <- "../../../Single Cell/2026Sept_alevin/raw_data/joint_t2g.tsv"
sample_sheet_path <- "raw_data/sample_sheet.txt"
```

The `tx2gene` file maps transcript IDs to gene IDs. It **must come from the same annotation as the kallisto index**. The script checks this by comparing the transcript IDs in the first sample with the file, and stops if fewer than 95% match. If the only difference is version suffixes (`.1`, `.2`), ask about `tximport`'s `ignoreTxVersion` option before changing anything.

| Output | What it is |
| --- | --- |
| `raw_data/txi_kallisto.rds` | The full `tximport` object (counts, TPM, and gene lengths). **This is the input for everything downstream**, including DESeq2. |
| `raw_data/kallisto_rawcounts.csv` | Rounded estimated counts, **for inspection only**. Don't use it as DESeq2 input: it drops the gene length information. |

> **Salmon:** the Salmon import follows the same pattern, but that script hasn't been updated to use the shared sample sheet yet. Don't use the old version for new analyses.

### Genome route: STAR + featureCounts

`import_star.R` reads either a combined featureCounts table or STAR's per-sample `ReadsPerGene.out.tab` files.

```r
base_dir          <- "/Volumes/Cell_Biology/AllardLab/elissa/DESeq_Sept2026/"
star_dir          <- "star_v2"
sample_sheet_path <- "raw_data/sample_sheet.txt"
star_input        <- "featurecounts"   # or "readspergene"
fc_file           <- "all_samples_featurecounts.txt"
rpg_col           <- 2                 # readspergene only
```

- **`star_input = "featurecounts"`** reads the combined table named by `fc_file`. It keeps the `Length` column, which you need for TPM.
- **`star_input = "readspergene"`** reads the per-sample files. Choose `rpg_col` to match your library: 2 is unstranded, 3 is read 1 on the same strand as the gene, and 4 is read 1 on the reverse strand (for example, dUTP/TruSeq stranded). The script prints the total counts in each column per sample. For an unstranded library, columns 3 and 4 are about equal. For a stranded library, one is much larger than the other. These files don't include gene lengths.
- **For featureCounts, strandedness was set when you ran featureCounts** (the `-s` flag). The import script can't check it.

| Output | What it is |
| --- | --- |
| `raw_data/star_rawcounts.csv` | Integer gene counts, columns in sheet order. The input for DESeq2. |
| `raw_data/star_gene_lengths.csv` | Gene lengths from featureCounts. Needed to calculate TPM. Not created for the `ReadsPerGene` route. |

The script **stops if the counts aren't integers** instead of rounding them. Non-integer counts usually mean fractional assignment (for example, featureCounts `-M --fraction`), and DESeq2 expects integers. Check the featureCounts options rather than rounding.

## What a good import looks like

Check the console output before moving on:

- **"Sample sheet and ... agree on N sample(s)"** with the N you expect. If any samples were skipped with `include = FALSE`, they're listed.
- **Library sizes** (total counts per sample in millions). Values should be broadly similar. A sample with a far smaller total than the rest deserves a look before you analyze it.
- **kallisto only:** the percentage of transcript IDs covered by `tx2gene` should be close to 100%.
- **The dimensions** (genes × samples) match what you expect.

## If the script stops

| Message | What it means | What to do |
| --- | --- | --- |
| `Sample sheet not found` | There's no `raw_data/sample_sheet.txt`. | Finish steps 1 and 2. Check you saved it under that exact name. |
| `Sample sheet mismatch: In ... but not in the sample sheet` | A sample on disk has no row. | Add a row. Use `include = FALSE` to leave it out deliberately. |
| `Sample sheet mismatch: In the sample sheet ... but not found` | A row marked `include = TRUE` has no data. | Check for a misspelled name or an unfinished run. Or set `include = FALSE`. |
| `Duplicate SampleName values` / `Duplicate sample names after cleaning` | Two samples have the same name once suffixes are stripped. | Rename one, or check that the same sample isn't present twice. |
| `Incomplete or missing abundance.h5` | A kallisto run didn't finish. | Re-run kallisto, or set `include = FALSE` in the sheet. |
| `tx2gene does not match the kallisto index` | The transcript map is from a different annotation. | Use the annotation the index was built from. |
| `Non-integer counts found` | featureCounts used fractional assignment. | Check the featureCounts options. Don't round. |
| `'include' must be TRUE or FALSE` | A blank or misspelled value in `include`. | Fix the cell. |

## What you have now

- **A curated sample sheet** (`raw_data/sample_sheet.txt`) that records every sample and every exclusion.
- **A count object whose columns are in the same order as the sheet**: `txi_kallisto.rds` or `star_rawcounts.csv` (+ `star_gene_lengths.csv`).

Next: [How do we compare gene expression levels?](link)