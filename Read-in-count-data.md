# Preparing your data: the sample sheet and import

Before any calculations, you need two things: a **sample sheet** that records which samples are in your analysis and what they are, and a **count object in R** that matches that sheet exactly. Our scripts build both and stop if anything disagrees, so a sample can't be silently dropped, misnamed, or put in the wrong order.

## Contents

1. [Steps](#steps)
2. [Before you start: set up your project](#before-you-start-set-up-your-project)
3. [Step 1: Generate the sample sheet template](#step-1-generate-the-sample-sheet-template)
4. [Step 2: Fill in the template](#step-2-fill-in-the-template)
5. [Step 3: Import your data](#step-3-import-your-data)
   - [Transcriptome route: kallisto or Salmon](#transcriptome-route-kallisto-or-salmon)
   - [Genome route: STAR and featureCounts](#genome-route-star-and-featurecounts)
6. [What a good import looks like](#what-a-good-import-looks-like)
7. [If the script stops](#if-the-script-stops)
8. [What you have now](#what-you-have-now)

## Steps

1. **Quantify your reads** with STAR + featureCounts, kallisto, or Salmon. Read quantification approach and the reference you use should be the same for all the samples in a given analysis.
2. **Generate the sample sheet template.** The script lists the samples it finds in your input directory.
3. **Fill in the template** and save it as `raw_data/sample_sheet.txt`.
4. **Run the import script**. It checks your data against the sheet.

The sheet comes before import because the import scripts use it to decide which samples to load and in what order.

## Before you start: set up your project

All of our scripts assume R is running from one folder, your **project directory**. The scripts, the sample sheet, and every output live there, and relative paths like `raw_data/sample_sheet.txt` start from it.

**We recommend making an RStudio project for each analysis.** When you open a project, RStudio sets the working directory to the project folder automatically, so the paths in the scripts just work. It also keeps each analysis self-contained, and reopening the project later puts you back where you were.

1. Make a new folder for your analysis, for example `slug_starvation_DE/`.
2. In RStudio, choose **File > New Project > Existing Directory** and select that folder. RStudio creates a `.Rproj` file inside it.
3. Copy the lab scripts into the folder: `sample_sheet_helpers.R`, `00_sample_sheet_generator.R`, the import script for your route, and the calculation script.
4. Check that R is in the right place by running `getwd()` in the console. It should print your project folder.

From then on, open the analysis by double-clicking the `.Rproj` file, or by using **File > Open Project**.

### What the folders look like

Once you quantify your reads on O2, you should move the count files (quantification output) to permanent storage on `research.files`. Your R scripts can access them there as long as `research.files` is mounted, and once you are done with the steps on this page you will not need to load them again, unless you add samples, change which samples are included, or reorder the sample sheet (in which case you re-run the import). 

Your **project folder** is separate from your quantification output - it should be on your local machine because automatic saving with RStudio is not reliable with `research.files` unmounting if you happen to lose connection. 

The scripts read the quantification output from `quant_dir`, which can be anywhere (including `research.files`). They write everything else into the project folder.

**Quantification output** (read by the scripts, never edited or changed by scripts):

```
research.files/.../DEproject_date/       <- quant_dir
├── kallisto/
│   ├── Ec1MS1_R1_001_kallisto/
│   ├── Ec1MS2_R1_001_kallisto/
│   └── ...
├── salmon/                              (if you used Salmon)
│   └── Ec1MS1_R1_001_salmon/ ...
└── star_v2/                             (if you used STAR)
    └── all_samples_featurecounts.txt
```

**Your project folder** (where you work). The comments show what creates each file:

```
slug_starvation_DE/                      <- the RStudio project folder
├── slug_starvation_DE.Rproj             <- double-click to open the project
│
├── sample_sheet_helpers.R               <- shared functions; loaded by the other scripts
├── 00_sample_sheet_generator.R          <- Run this to generate a template sample sheet
├── 01_transcriptome_import.R            <- Use this if you quantified with kallisto or Salmon (txm ref)
├── 01_STAR_import.R                     <- Use this if you quantified with STAR (genome ref)
├── ....                                 <- more workflow scripts...
│
├── raw_data/
│   ├── sample_sheet_TEMPLATE_updated.txt   <- made by the generator (Step 1)
│   ├── sample_sheet.txt                    <- you save this after filling in the template
│   ├── txi_kallisto.rds                    <- made by the transcriptome import (or txi_salmon.rds)
│   ├── kallisto_rawcounts.csv              <- made by the transcriptome import (or salmon_rawcounts.csv; for inspection only)
│   ├── star_rawcounts.csv                  <- made by the STAR import
│   └── star_gene_lengths.csv               <- made by the STAR import (featureCounts only)
│
└── manual_calcs/                        <- made by next page
    ├── tpm.csv
    ├── normalized_counts.csv
    ├── size_factors.csv
    ├── sample_key.csv
    └── *.png
```

You never need to create directories (e.g. `raw_data/`) yourself. The scripts will make them if they are missing.


### Which scripts do you run?

| Script | What it does |
| --- | --- |
| `00_sample_sheet_generator.R` | Makes the sample sheet template |
| `raw_data/sample_sheet_TEMPLATE.txt` | Open in excel, fill, save as `raw_data/sample_sheet.txt` |
| `01_transcriptome_import.R` | Imports kallisto or Salmon output |
| `01_STAR_import.R` | Imports STAR + featureCounts output |
| *(next page)* | The calculation script |

Run **one** of the two import scripts, depending on your quantification approach.

`sample_sheet_helpers.R` is not run on its own, and you never need to open or run it. It only defines functions, and every other script loads it automatically with `source("sample_sheet_helpers.R")` on its first lines. It holds the sample-name cleaning rule and the sheet checks, so all scripts treat names the same way. Keep it in the project folder and don't edit it per project.

### A few habits

- Run each script with the **Source** button, or `source("script_name.R")`, so the whole script runs in order. If you run a script line by line, run the `source("sample_sheet_helpers.R")` line first.
- Each script has a **FILL IN HERE** block at the top. Edit only that block.
- If you get `cannot open file 'sample_sheet_helpers.R'` or `could not find function "read_sample_sheet"`, R probably isn't in your project folder. Run `getwd()`, and reopen the project if the path is wrong.

## Step 1: Generate the sample sheet template

`00_sample_sheet_generator.R` finds the samples your quantification step produced, cleans their names, and writes a template with one row per sample.

Edit the settings at the top:

```r
quant_source <- "kallisto"             # "kallisto", "salmon", or "star"
quant_dir    <- "path_to_raw_counts"   # folder containing kallisto/, salmon/, or the STAR folder
out_path     <- "raw_data/sample_sheet_TEMPLATE_updated.txt"
overwrite    <- FALSE
```

**`quant_source` tells the script where to look for samples:**

| `quant_source` | Where it looks | Where the sample name comes from |
| --- | --- | --- |
| `"kallisto"` | `quant_dir/kallisto/` | Folders ending in `_kallisto` |
| `"salmon"` | `quant_dir/salmon/` | Folders ending in `_salmon` |
| `"star"` with `star_input = "featurecounts"` | The `star_dir` folder, in the file named by `fc_file` | The column headers of the featureCounts table |
| `"star"` with `star_input = "readspergene"` | The `star_dir` folder, in every `*ReadsPerGene.out.tab` | The file names (or the parent folder names) |

For STAR, also set `star_dir`, `star_input`, and `fc_file` in the block just below the main settings. The script ignores them for kallisto and Salmon.

- **`quant_dir`** is the folder that contains your quantification output.
- **`overwrite`** should stay `FALSE`. The script stops if the template already exists, so a re-run can't wipe out annotations you've entered.

**Sample names are cleaned.** Tool-specific suffixes are stripped so the same sample gets the same name from every tool:

| What's on disk | Cleaned `SampleName` |
| --- | --- |
| `Ec1MS1_R1_001_kallisto/` (a folder) | `Ec1MS1` |
| `Ec1MS1_R1_001_salmon/` (a folder) | `Ec1MS1` |
| `star_v2/Ec1MS1_R1_001_Aligned.sortedByCoord.out.bam` (a featureCounts column header) | `Ec1MS1` |
| `Ec1MS1_ReadsPerGene.out.tab` (a file) | `Ec1MS1` |

This is how names match between kallisto, Salmon, STAR, and the sheet.

**Existing annotations are carried over.** If `raw_data/sample_sheet.txt` already exists, the script copies its `DisplayName`, `include`, and annotation values into the matching rows. It then prints:

- **New samples** that aren't in the old sheet and need annotating.
- **Missing samples** that are in the old sheet but no longer on disk.
- **Samples with blank annotation columns**, which you need to fill in.

**What it saves:** `raw_data/sample_sheet_TEMPLATE_updated.txt`, a tab-delimited file with one row per sample.

## Step 2: Fill in the template

Open the template and fill in one row per sample. Save the finished version as **`raw_data/sample_sheet.txt`**. This is the file all later scripts read.

| SampleName | DisplayName | include | detailed | tissue | timepoint |
| --- | --- | --- | --- | --- | --- |
| EcWF1  | slug_1 | TRUE | whole slug, well-fed on Bryopsis | slug | 0 |
| Ec7DS1 | slug_7DS1 | TRUE | whole slug, 7 days starved | slug | 7 |
| Ec7DS2 | slug_7DS2 | TRUE | whole slug, 7 days starved | slug | 7 |
| Ec7DS3 | slug_7DS3 | TRUE | whole slug, 7 days starved | slug | 7 |
| Ec1MS1 | slug_1MS1 | TRUE | whole slug, 1 month starved | slug | 30 |
| Ec1MS2 | slug_1MS2 | TRUE | whole slug, 1 month starved | slug | 30 |
| Ec1MS3 | slug_1MS3_lowRNA | FALSE | excluded: low RNA yield | slug | 30 |

| Column | What to enter |
| --- | --- |
| `SampleName` | **Don't edit.** It matches your sample to its files on disk. |
| `DisplayName` | The label that appears in plots, tables, and saved results. It starts out the same as `SampleName`. Edit it freely, or leave it blank to keep the original. Names must be unique. |
| `include` | `TRUE` or `FALSE`. Set `FALSE` to exclude a sample (failed QC, unfinished run). Keep the row: the exclusion stays on record. |
| `detailed` | Detailed annotations of the sample |
| `tissue`, `timepoint`, etc... | Group definitions that you might want to use for analysis. The comparison on the calculation page uses one of these columns (`tissue` by default). |

**Rules for filling it in**

- **One row per biological sample.** Replicates are separate rows with the *same* label in the grouping column (for example, two rows with `slug`). Use exactly the same spelling and capitalization: `Slug` and `slug` count as different groups.
- **Don't leave the grouping column blank** for included samples. The fold-change code stops if it finds blanks.
- **Every sample on disk needs a row.** A sample that's on disk but missing from the sheet is an error. To leave one out deliberately, add it with `include = FALSE`.
- **Why two names?** Renaming `SampleName` would stop it from matching the files, and the scripts would stop with a mismatch error. `DisplayName` is only a label, so changing it never affects which files are read. You can change it at any time without re-importing.
- **Use letters, numbers, and underscores** in display names. Spaces and special characters can cause trouble in column headers and plot labels.
- **Keep the file tab-delimited**, with the header row intact. If you edit it in Excel, save as *Text (Tab delimited)*, avoid commas and quotation marks in your annotations (Excel can add quotes that the scripts will read literally), and check that Excel didn't reformat sample names like `1-2` as dates. A text editor or RStudio is safer.
- **Extra columns are fine** (for example `batch` or `donor`) and are read along with the others. But the generator only carries over `DisplayName`, `include`, `detailed`, `tissue`, and `timepoint`, so if you add columns and later regenerate the template, copy them over by hand. The script prints which columns it didn't carry over.

**The order of rows in the sheet is the order of columns** in every count matrix from here on. The generator sorts names alphabetically, so that's the default. If you reorder rows later, re-run the import so the saved counts match the sheet.

## Step 3: Import your data

Run the import script for your route. Both:

- read `raw_data/sample_sheet.txt` (and stop if it's missing),
- compare the samples on disk with the sheet and **stop on any mismatch**,
- load only the `include = TRUE` samples, in sheet order,
- save their output to `raw_data/`.

### Transcriptome route: kallisto or Salmon

`01_transcriptome_import.R` handles both tools. Set `quant_source` to `"kallisto"` or `"salmon"`, and everything else works the same.

#### What the raw data looks like

kallisto and Salmon quantify **transcripts**, not genes. Each sample gets its own folder:

```
kallisto/
├── Ec1MS1_R1_001_kallisto/
│   ├── abundance.h5      <- the file the script reads
│   ├── abundance.tsv     <- the same table, as plain text
│   └── run_info.json
├── Ec1MS2_R1_001_kallisto/
└── ...
```

Inside is one row per transcript. This is a kallisto `abundance.tsv`:

| target_id | length | eff_length | est_counts | tpm |
| --- | --- | --- | --- | --- |
| TX0001 | 2150 | 1901.2 | 812.4 | 38.2 |
| TX0002 | 1480 | 1231.2 | 190.0 | 13.8 |
| TX0003 | 960 | 711.2 | 56.0 | 7.0 |

Salmon's `quant.sf` holds the same information under different column names: `Name`, `Length`, `EffectiveLength`, `TPM`, `NumReads`. Both tools report **estimated** counts, so they are not whole numbers. `eff_length` is the transcript length adjusted for the fact that a fragment can't start at the very end of a transcript.

The **`tx2gene` file** tells the script which gene each transcript belongs to:

| TXNAME | GENEID |
| --- | --- |
| TX0001 | GENE001 |
| TX0002 | GENE001 |
| TX0003 | GENE002 |

<details>
<summary>Print the real thing from your own data</summary>

```r
# kallisto
head(read.table("path_to_raw_counts/kallisto/Ec1MS1_R1_001_kallisto/abundance.tsv",
                header = TRUE, sep = "\t"))

# Salmon
head(read.table("path_to_raw_counts/salmon/Ec1MS1_R1_001_salmon/quant.sf",
                header = TRUE, sep = "\t"))

# tx2gene
head(read.table("path_to_tx2gene.tsv", sep = "\t"))
```
</details>

#### What the script does

1. **Reads the sample sheet** and the `tx2gene` file.
2. **Finds the sample folders**, cleans their names, and **checks them against the sheet**. It stops on any mismatch.
3. **Checks that every quantification file is present and a reasonable size.** It stops, rather than skipping, if one looks incomplete.
4. **Checks that `tx2gene` matches your index.** It compares the transcript IDs in the first sample with `tx2gene` and stops if fewer than 95% are found.
5. **Runs `tximport`**, which adds up the transcripts of each gene. In the example above, `TX0001` and `TX0002` both belong to `GENE001`, so its estimated count is 812.4 + 190.0 = 1002.4. The result is one row per gene and one column per sample, in sheet order:

| gene | Ec1MS1 | Ec7DS1 |
| --- | --- | --- |
| GENE001 | 1002.4 | 733.9 |
| GENE002 | 56.0 | 61.3 |

`tximport` also keeps a gene-level TPM matrix (`txi$abundance`) and a gene length for every gene in every sample (`txi$length`). The length differs between samples because it is averaged using each sample's own transcript abundances.

#### Settings

```r
quant_source      <- "kallisto"             # or "salmon"
quant_dir         <- "path_to_raw_counts"   # folder that contains kallisto/ or salmon/
tx2gene_path      <- "path_to_tx2gene.tsv"
sample_sheet_path <- "raw_data/sample_sheet.txt"
out_dir           <- "raw_data"
```

The `tx2gene` file **must come from the same annotation as the index you quantified against**. If the only difference is version suffixes (`.1`, `.2`), ask about `tximport`'s `ignoreTxVersion` option before changing anything.

#### What it saves

The file names use the tool you chose (`kallisto` or `salmon`).

| Output | What it is |
| --- | --- |
| `raw_data/txi_kallisto.rds` (or `txi_salmon.rds`) | The full `tximport` object: counts, TPM, and gene lengths. **This is the input for everything downstream**, including DESeq2. |
| `raw_data/kallisto_rawcounts.csv` (or `salmon_rawcounts.csv`) | The counts table above, rounded to whole numbers, with a `gene_name` column. **For inspection only.** Don't use it as DESeq2 input: it drops the gene length information. |

If you use Salmon, set `txi_path` on the calculation page to `raw_data/txi_salmon.rds`.

### Genome route: STAR and featureCounts

`01_STAR_import.R` reads either a combined featureCounts table or STAR's per-sample `ReadsPerGene.out.tab` files. Set `star_input` to say which.

#### What the raw data looks like

**featureCounts** produces one combined table for all samples. The first line is a comment, then a header. Columns 1 to 6 describe the gene, and each remaining column holds one sample's counts. Genes with several exons list their coordinates separated by semicolons. This example is shortened:

| Geneid | Chr | Start | End | Strand | Length | Ec1MS1 | Ec7DS1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| GENE001 | scaf1;scaf1 | 1200;3400 | 2100;4000 | +;+ | 1502 | 987 | 721 |
| GENE002 | scaf1 | 9000 | 9800 | - | 801 | 52 | 64 |

In the real file, the sample columns are named after your BAM files (for example `star_v2/Ec1MS1_R1_001_Aligned.sortedByCoord.out.bam`), and the script cleans them to `Ec1MS1`. `Length` is the total length of the gene's exons.

**`ReadsPerGene.out.tab`** is STAR's own per-sample count file. It has no header. The first four rows are summary lines, then there is one row per gene. The three count columns are for different library types:

```
N_unmapped       120344    120344    120344
N_multimapping   2210033   2210033   2210033
N_noFeature      1544210   9122011   1203320
N_ambiguous      50321     10230     30112
GENE001          987       12        975
GENE002          52        3         49
```

| Column | Counts reads that... | Use for |
| --- | --- | --- |
| 2 | map to the gene on either strand | Unstranded libraries |
| 3 | map with read 1 on the same strand as the gene | Stranded libraries, forward |
| 4 | map with read 1 on the opposite strand | Stranded libraries, reverse (for example dUTP/TruSeq stranded) |

In this example, column 4 is close to column 2 and column 3 is small, so the library is reverse-stranded and you would set `rpg_col <- 4`. For an unstranded library, columns 3 and 4 are about equal.

<details>
<summary>Print the real thing from your own data</summary>

```r
# featureCounts: gene info plus the first two samples
head(read.table("path_to_raw_counts/star_v2/all_samples_featurecounts.txt", header = TRUE,
                sep = "\t", skip = 1, check.names = FALSE)[, 1:8])

# ReadsPerGene: the four summary rows and the first genes
head(read.table("path_to_a_ReadsPerGene.out.tab", sep = "\t"), 8)
```
</details>

#### What the script does

1. **Reads the sample sheet.**
2. **Reads the counts** from the featureCounts table or the `ReadsPerGene` files. For `ReadsPerGene`, it drops the four summary rows, prints the total counts in each column so you can check strandedness, and checks that all files list the same genes in the same order.
3. **Cleans the sample names and checks them against the sheet.** It stops on any mismatch.
4. **Puts the columns in sheet order**, keeping only `include = TRUE` samples.
5. **Checks the counts are whole numbers.** It stops if they aren't, rather than rounding.
6. **Saves the counts** and, for featureCounts, the gene lengths.

#### Settings

```r
quant_dir         <- "path_to_raw_counts"
out_dir           <- "raw_data"
star_dir          <- "star_v2"
sample_sheet_path <- "raw_data/sample_sheet.txt"
star_input        <- "featurecounts"   # or "readspergene"
fc_file           <- "all_samples_featurecounts.txt"
rpg_col           <- 2                 # readspergene only: 2, 3, or 4 (see above)
```

- **`star_input = "featurecounts"`** reads the combined table named by `fc_file`. It keeps the `Length` column, which you need for TPM.
- **`star_input = "readspergene"`** reads the per-sample files. These files don't include gene lengths.
- **For featureCounts, strandedness was set when you ran featureCounts** (the `-s` flag). The import script can't check it.

#### What it saves

| Output | What it is |
| --- | --- |
| `raw_data/star_rawcounts.csv` | Integer gene counts, one row per gene and one column per sample, in sheet order. The input for DESeq2. |
| `raw_data/star_gene_lengths.csv` | Gene lengths from featureCounts (`gene_name`, `length`). Needed to calculate TPM. Not created for the `ReadsPerGene` route. |

`star_rawcounts.csv` looks like this:

| gene_name | Ec1MS1 | Ec7DS1 |
| --- | --- | --- |
| GENE001 | 987 | 721 |
| GENE002 | 52 | 64 |

The script **stops if the counts aren't integers**. Non-integer counts usually mean fractional assignment (for example, featureCounts `-M --fraction`), and DESeq2 expects integers. Check the featureCounts options rather than rounding.

## What a good import looks like

Check the console output before moving on:

- **"Sample sheet and ... agree on N sample(s)"** with the N you expect. If any samples were skipped with `include = FALSE`, they're listed.
- **Library sizes** (total counts per sample in millions). Values should be broadly similar. A sample with a far smaller total than the rest deserves a look before you analyze it.
- **kallisto or Salmon only:** the percentage of transcript IDs covered by `tx2gene` should be close to 100%.
- **The dimensions** (genes × samples) match what you expect.

## If the script stops

| Message | What it means | What to do |
| --- | --- | --- |
| `Sample sheet not found` | There's no `raw_data/sample_sheet.txt`. | Finish Steps 1 and 2. Check you saved it under that exact name. |
| `could not find function "read_sample_sheet"` (or `clean_sample_names`) / `cannot open file 'sample_sheet_helpers.R'` | The helpers file didn't load, usually because R isn't in your project folder. | Run `getwd()`. Open the project (the `.Rproj` file) and check that `sample_sheet_helpers.R` is in that folder. |
| `quant_source must be ...` | The setting is misspelled. | Use `"kallisto"`, `"salmon"`, or `"star"` in the generator. Use `"kallisto"` or `"salmon"` in the transcriptome import. |
| `Folder not found` / `No samples found` / `quant_dir not found` | `quant_dir` or the folder layout doesn't match what the script expects. | Check `quant_dir`, and that sample folders end in `_kallisto` or `_salmon`. |
| `Template already exists` | The generator won't overwrite an existing template. | Move or rename the old template. |
| `Sample sheet mismatch: In ... but not in the sample sheet` | A sample on disk has no row. | Add a row. Use `include = FALSE` to leave it out deliberately. |
| `Sample sheet mismatch: In the sample sheet ... but not found` | A row marked `include = TRUE` has no data. | Check for a misspelled name or an unfinished run, or set `include = FALSE`. |
| `Duplicate SampleName values` / `Duplicate sample names after cleaning` | Two samples have the same name once suffixes are stripped. | Rename one, or check that the same sample isn't present twice. |
| `Duplicate DisplayName values` | Two samples share a display name. | Make each display name unique. |
| `Incomplete or missing abundance.h5` / `quant.sf` | A quantification run didn't finish. | Re-run it, or set `include = FALSE` in the sheet. |
| `tx2gene does not match the ... index` | The transcript map is from a different annotation. | Use the annotation the index was built from. |
| `Non-integer counts found` | featureCounts used fractional assignment. | Check the featureCounts options. Don't round. |
| `'include' must be TRUE or FALSE` | A blank or misspelled value in `include`. | Fix the cell. |

## What you have now

- **A curated sample sheet** (`raw_data/sample_sheet.txt`) that records every sample, every exclusion, and a display name for each.
- **A count object whose columns are in the same order as the sheet**: `txi_kallisto.rds` or `txi_salmon.rds`, or `star_rawcounts.csv` (+ `star_gene_lengths.csv`).

Next: [[Calculate TPM and Fold Change]]