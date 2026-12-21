Raw counts can't be compared directly between samples for many different reasons, as we will explore below. 

This page shows how to calculate CPM, TPM, fold change, and DESeq2's normalization by hand, to help build familiarity and intuition with these kinds of data. The code starts from the data import, so you should have already run the following scripts (see [[Read in count data]] if you are confused):
* Sample sheet setup
    * `sample_sheet_helpers.R`
    * `00_sample_sheet_generator.R`
* Data import
    * `01_transcriptome_import.R` (for kallisto/Salmon) *or* `01_STAR_import.R` (for STAR)

Two things about the calculations:
- They are for **learning and checking**. Wherever possible, the hand calculation is compared against the established tool.
- The DESeq2 model and statistical tests are **not** reimplemented by hand. The last section shows what they add.


## Setup: load the data

This page starts from the outputs of [[Read in count data]]: `raw_data/txi_kallisto.rds` and `raw_data/sample_sheet.txt`. The code below loads them and checks that the columns of the count matrix are in the same order as the included samples in the sheet. Everything that follows relies on that.

### What is tximport?

kallisto and Salmon measure **transcripts**, but we often want to compare **genes** (unless your are interested in differences between isoforms). **tximport** is an R package (from Bioconductor) that bridges the two. It reads each sample's quantification file and, using a `tx2gene` table, adds up the transcripts that belong to each gene. The import script ran it for you and saved the result as `txi_kallisto.rds` (or `txi_salmon.rds`).

The result, `txi`, is a list of matrices with one row per gene and one column per sample:

| Element | What it holds |
| --- | --- |
| `txi$counts` | Estimated counts per gene (the sum over the gene's transcripts) |
| `txi$abundance` | Gene-level TPM, as reported by kallisto or Salmon |
| `txi$length` | An average transcript length for each gene in each sample |
| `txi$countsFromAbundance` | A label recording how the counts were made. We use `"no"`: the counts are the original estimates, with no rescaling. |

**Why not just add up the counts yourself?** The counts would be fine. The problem is length. If a gene uses a longer isoform in one condition and a shorter one in another, its average transcript length changes between samples. That change alters how many reads the gene gets without any change in expression, and can produce false differences. tximport keeps a length for every gene in every sample, and `DESeqDataSetFromTximport()` uses those lengths to correct for the shift (Soneson, Love & Robinson 2015, *F1000Research*). That is why we pass the whole `txi` object to DESeq2 instead of a table of counts, and why `kallisto_rawcounts.csv` is only for looking at.

You can look inside the object yourself:

```r
names(txi)          # "abundance" "counts" "length" "countsFromAbundance"
dim(txi$counts)     # genes x samples
txi$counts[1:3, 1:3]
```

### Load the data

```r
library(DESeq2)
library(ggplot2)
source("sample_sheet_helpers.R")

txi   <- readRDS("raw_data/txi_kallisto.rds")    # use txi_salmon.rds if you used Salmon
sheet <- read_sample_sheet("raw_data/sample_sheet.txt")

## Columns of the count matrix must match the included samples, in the same order
stopifnot(identical(colnames(txi$counts), sheet$included$SampleName))

meta <- sheet$included
for (m in c("counts", "abundance", "length")) colnames(txi[[m]]) <- meta$DisplayName

counts   <- txi$counts
gene_len <- txi$length

group_col        <- "tissue"
group_a          <- "CHANGE_ME_reference"
group_b          <- "CHANGE_ME_comparison"
gene_of_interest <- NULL
out_dir          <- "manual_calcs"
```

`counts` is a genes × samples matrix of estimated counts. `gene_len` is a genes × samples matrix of gene lengths. The lengths differ between samples because tximport averages transcript effective lengths using each sample's own abundances.

Set `group_col`, `group_a`, and `group_b` to a column and two values from your sample sheet. They are used in the fold-change section, and `group_a` is the reference. Set `gene_of_interest` to a gene you expect to be highly expressed (for example, a fluorescent protein), or leave it `NULL`.

## 1. Raw counts depend on sequencing depth and library composition

**Depth.** A library sequenced twice as deeply produces about twice as many counts for the same gene, even if nothing biological changed. Compare the library sizes across your samples. If they differ, raw counts can't be compared directly.

**Composition.** Reads in a library are shared among all genes. If a few genes take up a large share, every other gene gets a smaller share, even if its RNA amount hasn't changed. As a rough check, calculate what share of each library the 10 most abundant genes take. A sample where that share is much higher than the others is a warning sign.

```r
## Raw counts depend on how deeply each library was sequenced.
lib_size <- colSums(counts)
print(round(lib_size / 1e6, 2))

ggplot(data.frame(sample  = factor(names(lib_size), levels = names(lib_size)),
                  million = lib_size / 1e6),
       aes(sample, million)) +
  geom_col() +
  theme(axis.text.x = element_text(angle = 60, hjust = 1))

## Composition: what share of each library do the 10 most abundant genes take?
## A sample dominated by a few genes will push down everyone else's share.
top10_share <- apply(counts, 2, function(x) sum(sort(x, decreasing = TRUE)[1:10]) / sum(x))
cat("\nShare of library taken by the 10 most abundant genes:\n")
print(round(top10_share, 3))

ggplot(data.frame(sample = factor(names(top10_share), levels = names(top10_share)),
                  share  = top10_share),
       aes(sample, share)) +
  geom_col() +
  theme(axis.text.x = element_text(angle = 60, hjust = 1))
```

In this example we have an extremely varied dataset: samples from a starvation time series in the sea slug *Elysia clarki*, from its food algae *Bryopsis sp.* and FACS samples of the chloroplasts from the algae and plastid cells + kleptoplasts from the slug. They were all extracted with the same RNA extraction kit and library prepped using rRNA depletion.

![](https://github.com/Allard-Lab/Allard-Lab-Home/blob/main/images/DE_library_size.png)

You can see that the library depth of these samples varies dramatically. 

And the share that the top 10 genes have in each sample also varies. The plastid cell and plastid samples are expected to be much lower complexity libraries than the whole-slug and whole-algae samples and this is apparent here. However, the FACS chloroplasts from algae are quite different from the FACS kleptoplasts from the slug: 

![](https://github.com/Allard-Lab/Allard-Lab-Home/blob/main/images/DE_top10_share.png)

## 2. CPM: correct for library size

**Counts per million (CPM)** divides each count by the library size in millions. After this, every sample sums to one million, so differences in sequencing depth no longer matter.

CPM does **not** correct for gene length, or for the composition problem described above. The `stopifnot()` line checks that each column sums to one million.

CPM is calculated from the raw counts. In the next section, TPM is also calculated from the raw counts. Neither is built from the other.

```r
## CPM = count / (library size in millions)
cpm <- sweep(counts, 2, lib_size / 1e6, "/")
stopifnot(isTRUE(all.equal(unname(colSums(cpm)), rep(1e6, ncol(cpm)))))  # every sample sums to 1 million
```

## 3. TPM: correct for gene length, then library size
The adoption of TPM as a better metric for comparing gene expression across samples comes from two core assumptions:
1. **Fragmentation is roughly even along the transcript**. At the same number of RNA molecules, a longer gene produces more fragments than a shorter one during library prep. For example, a 4 kb transcript breaks into roughly four times as many fragments as a 1 kb transcript, so it contributes four times as many fragments to the pool. 
2. **Sequencing samples fragments at random, with equal probability for each**. Under this assumption, the longer gene gets about four times as many reads, even though both genes started with the same number of molecules.

There are real-life caveats to these two assumptions:
* GC content and fragment size. PCR amplification and cluster formation favor some fragments over others, so not every fragment has the same chance.
* Priming and fragmentation bias. Random hexamer priming and enzymatic fragmentation aren't perfectly uniform along a transcript.
* Coverage bias. Degraded RNA or poly(A) selection gives uneven coverage, such as more reads toward the 3′ end.
* Mappability. Reads from repetitive or highly similar regions are harder to assign, so those genes can be undercounted.

These effects are usually small compared with the length effect, which is why the correction works as a good approximation. They are also why TPM is a relative abundance estimate, not an exact measurement of molecules.

**Transcripts per million (TPM)** is calculated directly from the raw counts. It corrects for length first, then rescales each sample to sum to one million.

The order matters. Divide by length first, then rescale. Do this on the full gene set, because filtering first changes the denominator.

```r
## Order matters: divide by length FIRST, then rescale so each sample sums to 1 million.
## Do this on the FULL gene set. Filtering first would change the denominator.
if (any(gene_len <= 0)) stop("Some gene lengths are zero or negative; investigate before calculating TPM.")
rate       <- counts / gene_len                                 # length-adjusted: reads per base
tpm_manual <- sweep(rate, 2, colSums(rate), "/") * 1e6
stopifnot(isTRUE(all.equal(unname(colSums(tpm_manual)), rep(1e6, ncol(tpm_manual)))))
```

### Check your TPM against tximport's

tximport already provides gene-level TPM in `txi$abundance`, so you can check the hand calculation. tximport drops transcripts that are missing from `tx2gene`, so its columns may sum to slightly less than one million. The code rescales them before comparing, so it checks the shape rather than the total. A large difference usually means many transcripts were dropped.

```r
## Compare with the TPM tximport already provides.
## tximport drops transcripts missing from tx2gene, so its columns may sum to slightly less
## than 1e6; rescale before comparing so we are checking the shape, not the total.
cat("\ntximport abundance column sums (millions; ~1 if tx2gene covers the index):\n")
print(round(colSums(txi$abundance) / 1e6, 4))
tpm_txi <- sweep(txi$abundance, 2, colSums(txi$abundance), "/") * 1e6
rel_diff <- abs(tpm_manual - tpm_txi) / pmax(tpm_txi, 1)
cat("Max relative difference, manual TPM vs. tximport TPM:", signif(max(rel_diff), 3), "\n")
if (max(rel_diff) > 1e-3) {
  warning("Manual TPM and tximport TPM differ by more than 0.1% for some genes. ",
          "Check for genes with zero estimated abundance or transcripts missing from tx2gene.")
}
```

### How TPM and CPM differ

CPM and TPM are **two separate calculations, and both start from the raw counts.** You never calculate one from the other.

| | CPM | TPM |
| --- | --- | --- |
| Starts from | Raw counts | Raw counts |
| Calculation | Divide by library size (in millions) | Divide by gene length, then rescale so the sample sums to one million |
| Corrects for sequencing depth | Yes | Yes |
| Corrects for gene length | No | Yes |

**What "rescaled" means.** Dividing by length shrinks every value (a 2,000 bp gene's count becomes count/2,000), so the sample no longer sums to one million. Rescaling multiplies every gene in that sample by the same constant to bring the total back to one million. Because the constant is the same for every gene, it doesn't change how genes compare to each other within the sample.

**How the two results are related.** The two calculations are separate, but because both rescale by a single number per sample, their results are linked. Within one sample, TPM and CPM differ only by gene length and a constant. For every gene in the sample, (TPM ÷ CPM) × length is the same number. This is a property of the results, not a step in the workflow, and it is why the straight-line plot below has no scatter. You can check it:

```r
## (TPM / CPM) * length is the same for every gene within a sample, so max / min = 1
const_check <- sapply(seq_len(ncol(counts)), function(j) {
  keep <- counts[, j] > 0
  r <- (tpm_manual[keep, j] / cpm[keep, j]) * gene_len[keep, j]
  max(r) / min(r)
})
all.equal(const_check, rep(1, ncol(counts)))    # TRUE
```

The older RPKM/FPKM divide by library size first and length second, so their totals differ between samples. TPM divides by length first, which is why every TPM sample sums to the same number.

#### Toy example

Take two genes with the **same number of RNA molecules** (100 each), where one is 1 kb and the other is 4 kb. Our assumption is that a longer gene gives proportionally more fragments, so here the 4 kb gene yields four times as many. Raw counts and CPM make the long gene look four times more abundant. TPM corrects for length and shows the genes as equal. 

```r
toy2_len <- c(short = 1000, long = 4000)
toy2_mol <- c(short = 100,  long = 100)

toy2_count <- toy2_mol * toy2_len / 1000            # 1 fragment per molecule per kb
toy2_cpm   <- toy2_count / sum(toy2_count) * 1e6
toy2_rate  <- toy2_count / toy2_len
toy2_tpm   <- toy2_rate / sum(toy2_rate) * 1e6

toy2_df <- data.frame(
  gene    = factor(rep(names(toy2_len), 3), levels = names(toy2_len)),
  measure = factor(rep(c("Raw count", "CPM", "TPM"), each = 2),
                   levels = c("Raw count", "CPM", "TPM")),
  value   = c(toy2_count, toy2_cpm, toy2_tpm))

ggplot(toy2_df, aes(gene, value, fill = gene)) +
  geom_col() +
  facet_wrap(~ measure, scales = "free_y")
```

![](https://github.com/Allard-Lab/Allard-Lab-Home/blob/main/images/DE_tpm_length_toy.png)

#### Real data example

Now the same effect in real samples. Each panel takes the first sample of one group (`plastid_cell` on the left, `slug` on the right), sorts its genes into four groups by length, and plots TPM/CPM for each group. The dashed line is a ratio of 1, where TPM equals CPM. Short genes sit above it, because TPM boosts them, and long genes sit below it, because TPM shrinks them. The boxes step downward from left to right in both panels. Both panels share one y-axis, so you can see that the size of the correction differs between samples.

```r
groups <- c("plastid_cell", "slug")
k <- match(groups, meta[[group_col]])    # first sample of each group

len_df <- do.call(rbind, lapply(k, function(i) {
  keep <- counts[, i] > 0
  d <- data.frame(panel  = paste0(meta[[group_col]][i], " (", colnames(counts)[i], ")"),
                  length = gene_len[keep, i],
                  change = tpm_manual[keep, i] / cpm[keep, i])
  d$bin <- cut(d$length, breaks = quantile(d$length, 0:4 / 4), include.lowest = TRUE,
               labels = c("Shortest 25%", "Short-mid", "Long-mid", "Longest 25%"))
  d
}))

ggplot(len_df, aes(bin, change)) +
  geom_hline(yintercept = 1, linetype = "dashed") +
  geom_boxplot(outlier.shape = NA) +
  scale_y_continuous(trans = "log2") +
  facet_wrap(~ panel)
```

![](https://github.com/Allard-Lab/Allard-Lab-Home/blob/main/images/DE_tpm_cpm_by_length_bin.png)

#### Genes change rank relative to one another based on their length

CPM ranks genes by how many reads they received, and TPM ranks them after correcting for length. If the length correction matters, the order of the most abundant genes should change. Each panel takes the top 15 genes by either measure in one sample and connects each gene's CPM rank to its TPM rank. Color shows gene length. Lines that fall are long genes, and lines that climb are short genes. Rank 1 is the most abundant gene.

```r
groups <- c("plastid_cell", "slug")
k     <- match(groups, meta[[group_col]])    # first sample of each group
top_n <- 15

rank_df <- do.call(rbind, lapply(k, function(i) {
  r_cpm <- rank(-cpm[, i],        ties.method = "first")
  r_tpm <- rank(-tpm_manual[, i], ties.method = "first")
  sel   <- names(which(r_cpm <= top_n | r_tpm <= top_n))
  data.frame(panel     = paste0(meta[[group_col]][i], " (", colnames(counts)[i], ")"),
             gene      = rep(sel, 2),
             measure   = rep(c("CPM", "TPM"), each = length(sel)),
             rank      = c(unname(r_cpm[sel]), unname(r_tpm[sel])),
             length_kb = rep(unname(gene_len[sel, i]), 2) / 1000)
}))

ggplot(rank_df, aes(measure, rank, group = gene, colour = length_kb)) +
  geom_line() +
  geom_point() +
  scale_y_reverse() +
  scale_colour_gradient(trans = "log10") +
  facet_wrap(~ panel)
```

![](https://github.com/Allard-Lab/Allard-Lab-Home/blob/main/images/DE_rank_cpm_vs_tpm.png)

#### The exact relationship between TPM and CPM

The last two plots grouped genes by length or looked at only the top few. To see the whole relationship, we can plot every gene in one sample at once. Because TPM and CPM differ only by gene length and a constant for the sample, the points should fall on an exact straight line, with no scatter. Within one sample, plotting log₂(TPM/CPM) against log₁₀(length) should give a straight line.

```r
## Within one sample, log2(TPM/CPM) is a straight line against log10(length).
s1   <- 1    # which sample to show (column number)
keep <- counts[, s1] > 0

ggplot(data.frame(log10_length = log10(gene_len[keep, s1]),
                  log2_ratio   = log2(tpm_manual[keep, s1] / cpm[keep, s1])),
       aes(log10_length, log2_ratio)) +
  geom_point(size = 0.5, alpha = 0.3)
```

![](https://github.com/Allard-Lab/Allard-Lab-Home/blob/main/images/DE_tpm_vs_cpm_length.png)

Each point is one gene in one sample. The x-axis is the gene's length (log₁₀ scale). The y-axis is how much TPM changed that gene's value compared with CPM (log₂ scale):

* y = 0: TPM and CPM are the same for this gene.
* y > 0: TPM is higher than CPM. This happens for short genes, because the length correction boosts them.
* y < 0: TPM is lower than CPM. This happens for long genes, because the length correction shrinks them.

### What is TPM good for?

In section 1 we asked how much of each library the top 10 genes take, which is a check on library composition. TPM answers a different question: **which genes are abundant within a sample, relative to the others?** For example, you can list the genes that take up the largest share of the measured RNA.

```r
## What is TPM good for? Which genes are most abundant within a sample?
s1 <- 1    # which sample to show (column number)
cat("\nTop 10 genes by TPM in", colnames(counts)[s1], ":\n")
print(round(head(sort(tpm_manual[, s1], decreasing = TRUE), 10), 1))
```

TPM is also the right tool for a focal sample where you expect a particular gene to be highly expressed (such as a fluorescent protein). If you set `gene_of_interest`, this shows its raw count, CPM, TPM, and TPM rank in each sample. The rank is the number to look at.

```r
## Raw counts, CPM, and TPM for your gene of interest, side by side
if (!is.null(gene_of_interest)) {
  if (gene_of_interest %in% rownames(counts)) {
    goi <- data.frame(sample = colnames(counts),
                      raw_count = counts[gene_of_interest, ],
                      cpm = round(cpm[gene_of_interest, ], 1),
                      tpm = round(tpm_manual[gene_of_interest, ], 1),
                      tpm_rank = apply(tpm_manual, 2, function(x) rank(-x)[gene_of_interest]),
                      row.names = NULL)
    print(goi)
  } else {
    message("gene_of_interest '", gene_of_interest, "' not found among gene IDs.")
  }
}
```

## 4. When a share isn't an amount

TPM is each gene's **share** of the measured RNA. A share can change even when the amount doesn't. This toy example has ten equally long genes with no noise and no replicates, so the arithmetic is easy to follow.

- **Control:** 100 molecules of each gene.
- **Treated:** nine genes are unchanged at 100 molecules each, and the tenth jumps to 1,100.

Both samples are sequenced to the same depth (one million reads). The expected counts for each gene are proportional to its share of the molecules.

```r
## Ten equally long genes. Control: 100 molecules each. Treated: nine genes unchanged at 100
## molecules, the tenth jumps to 1,100. No noise, no replicates: the point is the arithmetic.
toy_len       <- rep(1000, 10)
toy_molecules <- cbind(control = rep(100, 10), treated = c(rep(100, 9), 1100))
rownames(toy_molecules) <- paste0("gene", 1:10)

## Sequence each sample to the same depth (1 million reads). Expected counts are proportional
## to each gene's SHARE of the molecules in that sample.
toy_depth  <- 1e6
toy_counts <- sweep(toy_molecules, 2, colSums(toy_molecules), "/") * toy_depth
print(toy_counts)    # unchanged genes: 100,000 -> 50,000 reads, though molecules did not change
```

The nine unchanged genes get half as many reads in the treated sample, because the tenth gene takes up more of the library. Calculating TPM leaves that drop in place:

```r
toy_rate <- toy_counts / toy_len
toy_tpm  <- sweep(toy_rate, 2, colSums(toy_rate), "/") * 1e6
cat("\nToy TPM (unchanged genes appear to halve):\n")
print(toy_tpm)
```

The unchanged genes go from 100,000 TPM to 50,000 TPM. Their share really did halve, but the number of molecules did not. More sequencing wouldn't fix this, because the problem is the denominator. This is why a DE method needs a different normalization.

## 5. DESeq2's normalization by hand: median of ratios

DESeq2 estimates a **size factor** for each sample from the typical gene, not from the total:

1. For each gene, the **reference** is the geometric mean of its counts across samples.
2. For each sample, calculate **count / reference** for every gene.
3. The sample's **size factor** is the **median** of those ratios.
4. **Normalized count** = count / size factor.

Genes with a zero in any sample have no geometric mean, so they don't contribute to the median. They are still normalized. The function below does steps 1–3.

```r
## Genes with a zero in any sample can't have a geometric mean, so they don't vote
## (but they are still normalized).
median_of_ratios <- function(mat) {
  stopifnot(is.matrix(mat), is.numeric(mat), all(is.finite(mat)), all(mat >= 0))
  eligible <- rowSums(mat == 0) == 0
  if (!any(eligible)) stop("No gene has a positive count in every sample; the ratio method can't be used.")
  log_mat    <- log(mat[eligible, , drop = FALSE])
  log_ref    <- rowMeans(log_mat)                          # log of geometric mean
  log_ratios <- sweep(log_mat, 1, log_ref, "-")
  list(size_factors = exp(apply(log_ratios, 2, median)),
       reference    = exp(log_ref),
       ratios       = exp(log_ratios),
       n_eligible   = sum(eligible))
}
```

### 5a. On the toy example

Run the function on the toy counts. The nine unchanged genes have a ratio of about 1.414 in control and 0.707 in treated, and they set the median. The abundant gene gets one vote in the median, not one vote per read.

```r
toy_mor <- median_of_ratios(toy_counts)
cat("\nToy reference (geometric mean per gene):\n"); print(round(toy_mor$reference, 1))
cat("Toy ratios (count / reference):\n");           print(round(toy_mor$ratios, 3))
cat("Toy size factors:\n");                         print(round(toy_mor$size_factors, 3))
```

Now divide by the size factors and compare fold changes from TPM with fold changes from normalized counts. In the TPM column, the nine unchanged genes show 0.5 and the changed gene shows 5.5. In the normalized column, the nine genes show 1 and the changed gene shows 11, which is the true change in molecules.

The final check confirms that the hand calculation matches DESeq2's own function.

```r
toy_norm <- sweep(toy_counts, 2, toy_mor$size_factors, "/")
cat("\nToy normalized counts:\n"); print(round(toy_norm))
toy_fc <- data.frame(gene = rownames(toy_counts),
                     fold_change_TPM        = round(toy_tpm[, "treated"] / toy_tpm[, "control"], 2),
                     fold_change_normalized = round(toy_norm[, "treated"] / toy_norm[, "control"], 2),
                     row.names = NULL)
print(toy_fc)    # TPM: nine genes 0.5, one gene 5.5. Normalized: nine genes 1, one gene 11.
stopifnot(isTRUE(all.equal(toy_mor$size_factors, estimateSizeFactorsForMatrix(toy_counts))))
```

**The assumption.** This worked because most genes were unchanged. If most genes move in the same direction, the median moves with them, and so does the reference.

### 5b. On your data

Run the same function on your counts. The printout shows how many genes voted in the median. The check against `estimateSizeFactorsForMatrix()` stops the script if the hand calculation and DESeq2's function disagree.

```r
mor <- median_of_ratios(counts)
cat("\nGenes voting in the median:", mor$n_eligible, "of", nrow(counts),
    "(genes with a zero in any sample don't vote)\n")
size_factors <- mor$size_factors
normalized_counts <- sweep(counts, 2, size_factors, "/")

## Check against DESeq2's own implementation on the same matrix
stopifnot(isTRUE(all.equal(size_factors, estimateSizeFactorsForMatrix(counts, type = "ratio"))))
cat("Manual size factors match DESeq2::estimateSizeFactorsForMatrix().\n")
```

Put the size factors next to the library sizes and top-10 shares from section 1. A sample with an unusually high top-10 share may have a size factor that doesn't track its library size, which suggests a composition difference.

```r
print(data.frame(sample = colnames(counts),
                 library_millions = round(lib_size / 1e6, 2),
                 size_factor = round(size_factors, 3),
                 top10_share = round(top10_share, 3),
                 row.names = NULL))
```

Each box shows the distribution of one sample's log₂ ratios. The dot marks the size factor, which is the middle of that distribution. The dashed line is zero, where a sample would sit if its counts matched the reference.

```r
## The size factor is the middle of each sample's distribution of ratios.
ratio_df <- data.frame(
  sample     = factor(rep(colnames(mor$ratios), each = nrow(mor$ratios)), levels = colnames(counts)),
  log2_ratio = as.vector(log2(mor$ratios)))
sf_df <- data.frame(sample  = factor(names(size_factors), levels = colnames(counts)),
                    log2_sf = log2(size_factors))

ggplot(ratio_df, aes(sample, log2_ratio)) +
  geom_hline(yintercept = 0, linetype = "dashed") +
  geom_boxplot(outlier.shape = NA) +
  geom_point(data = sf_df, aes(y = log2_sf)) +
  coord_cartesian(ylim = quantile(ratio_df$log2_ratio, c(0.01, 0.99))) +
  theme(axis.text.x = element_text(angle = 60, hjust = 1))
```

If you set `gene_of_interest`, you can compare its raw, normalized, and TPM values by group:

```r
## Raw vs. normalized for your gene of interest
if (!is.null(gene_of_interest) && gene_of_interest %in% rownames(counts)) {
  print(data.frame(sample = colnames(counts),
                   group = meta[[group_col]],
                   raw = round(counts[gene_of_interest, ]),
                   normalized = round(normalized_counts[gene_of_interest, ]),
                   tpm = round(tpm_manual[gene_of_interest, ], 1),
                   row.names = NULL))
}
```

## 6. Fold change and log₂ fold change

A **fold change** is a ratio: how many times higher or lower a gene is in one group than in another. We usually report it on a log₂ scale because that makes increases and decreases symmetric: a 2× increase is +1, a 2× decrease is −1, and no change is 0.

```r
cat("\nlog2 turns ratios into symmetric numbers: 2x up =", log2(2),
    "| 2x down =", log2(1/2), "| unchanged =", log2(1), "\n")
```

Before comparing groups, check that the columns you set at the top exist and that each group has samples. Printing the number of samples per group shows how much replication you have.

```r
grp <- meta[[group_col]]
if (is.null(grp)) stop("group_col '", group_col, "' is not a column in the sample sheet.")
if (anyNA(grp)) stop("Blank values in '", group_col, "' for included samples. Fill them in or set include = FALSE.")
if (!all(c(group_a, group_b) %in% grp)) {
  stop("group_a / group_b must both appear in '", group_col, "'. Values present: ",
       paste(unique(grp), collapse = ", "))
}
cat("Samples per group:\n"); print(table(grp))
```

Calculate the fold change from the mean normalized count of each group. A gene with a zero mean in either group has an infinite or undefined fold change, so those genes are set to `NA`.

```r
mean_a <- rowMeans(normalized_counts[, grp == group_a, drop = FALSE])
mean_b <- rowMeans(normalized_counts[, grp == group_b, drop = FALSE])

## Fold change = mean of group_b / mean of group_a (normalized counts).
cat("\nGenes with zero mean in group_a:", sum(mean_a == 0),
    "| in group_b:", sum(mean_b == 0), "(fold change is infinite or undefined)\n")
ok         <- mean_a > 0 & mean_b > 0
lfc_manual <- setNames(rep(NA_real_, nrow(counts)), rownames(counts))
lfc_manual[ok] <- log2(mean_b[ok] / mean_a[ok])
```

### Fold changes are unstable at low counts

A ratio of two small numbers can be large from noise alone. In this plot, the spread of fold changes should widen toward the left, where counts are low. A ratio can't tell you whether a large fold change is reproducible. DESeq2 estimates how much each gene varies between replicates, and uses that to judge whether a fold change is trustworthy.

```r
## Ratios of small numbers are unstable: the same ratio can come from noise.
## Watch the spread widen at low counts. This is why DESeq2 models variability.
base_mean <- (mean_a + mean_b) / 2

ggplot(data.frame(base_mean = base_mean[ok], lfc = lfc_manual[ok]),
       aes(base_mean, lfc)) +
  geom_hline(yintercept = 0) +
  geom_point(size = 0.5, alpha = 0.3) +
  scale_x_log10()
```

### TPM fold change vs. normalized-count fold change

This compares fold changes calculated two ways for the same genes. If most genes line up on the diagonal line, TPM and normalized counts mostly agree. Systematic departures from the line, such as a shift or a tilt, reflect the composition effect from section 4. Genes with a mean normalized count below 10 are left out, because their ratios are too noisy to compare.

```r
## TPM-based vs. normalized-count-based fold change: the difference is the composition effect.
tpm_mean_a <- rowMeans(tpm_manual[, grp == group_a, drop = FALSE])
tpm_mean_b <- rowMeans(tpm_manual[, grp == group_b, drop = FALSE])
ok_tpm     <- tpm_mean_a > 0 & tpm_mean_b > 0
lfc_tpm    <- setNames(rep(NA_real_, nrow(counts)), rownames(counts))
lfc_tpm[ok_tpm] <- log2(tpm_mean_b[ok_tpm] / tpm_mean_a[ok_tpm])
both <- ok & ok_tpm & base_mean >= 10

ggplot(data.frame(tpm = lfc_tpm[both], normalized = lfc_manual[both]),
       aes(tpm, normalized)) +
  geom_abline(slope = 1, intercept = 0) +
  geom_point(size = 0.5, alpha = 0.3) +
  coord_equal()
```

## 7. What DESeq2 adds

Normalization makes counts comparable. It doesn't tell you how much replicates vary, or whether a difference is reproducible. DESeq2 models that.

This block fits a DESeq2 model only to compare its fold changes with the hand calculation. The model needs at least two biological replicates per group, so the block is skipped otherwise.

Two things to expect:
- **The scaling factors will be similar to, not identical to, the manual ones.** With a `txi` object, DESeq2 uses gene-length-aware normalization factors, while the hand calculation uses counts only.
- **The fold changes should agree closely for well-expressed genes**, with more scatter at low counts.

The last line prints what the hand calculation cannot give you: the standard error (`lfcSE`) and the adjusted p-value (`padj`).

```r
n_per_group <- table(grp)[c(group_a, group_b)]
if (any(n_per_group < 2)) {
  message("Skipping Part 7: DESeq2 needs at least 2 biological replicates per group.")
} else {
  coldata <- data.frame(row.names = colnames(txi$counts),
                        group = relevel(factor(grp), ref = group_a))
  stopifnot(identical(rownames(coldata), colnames(txi$counts)))
  
  dds <- DESeqDataSetFromTximport(txi, colData = coldata, design = ~ group)
  dds <- DESeq(dds)
  res <- results(dds, contrast = c("group", group_b, group_a))
  
  ## The tximport route normalizes with gene-length-aware normalization factors,
  ## so DESeq2's scaling will be similar to, not identical to, the manual size factors.
  rel <- function(x) x / exp(mean(log(x)))
  nf  <- exp(apply(log(normalizationFactors(dds)), 2, median))
  cat("\nManual size factors vs. DESeq2 normalization factors (both rescaled to geometric mean 1):\n")
  print(data.frame(sample = colnames(counts),
                   manual = round(rel(size_factors), 3),
                   deseq2 = round(rel(nf), 3), row.names = NULL))
  
  cmp <- data.frame(manual = lfc_manual[rownames(res)],
                    deseq2 = res$log2FoldChange,
                    baseMean = res$baseMean)
  cmp <- cmp[is.finite(cmp$manual) & is.finite(cmp$deseq2) & cmp$baseMean >= 10, ]
  cat("\nCorrelation of manual and DESeq2 log2 fold changes (baseMean >= 10):",
      round(cor(cmp$manual, cmp$deseq2), 4), "\n")
  
  print(ggplot(cmp, aes(manual, deseq2)) +
          geom_abline(slope = 1, intercept = 0) +
          geom_point(size = 0.5, alpha = 0.3) +
          coord_equal())
  ## Expect close agreement for well-expressed genes and more scatter at low counts.
  ## What manual calculation can't give you: the standard error, p-value, and adjusted p-value.
  print(head(as.data.frame(res)[order(res$padj), c("baseMean", "log2FoldChange", "lfcSE", "padj")], 10))
}
```

## Save the outputs

Save TPM, normalized counts, and size factors as **separate** files. TPM describes relative abundance, and normalized counts are on a common scale for comparing samples.

```r
write.csv(data.frame(gene_name = rownames(tpm_manual), tpm_manual, check.names = FALSE),
          file.path(out_dir, "tpm.csv"), row.names = FALSE)
write.csv(data.frame(gene_name = rownames(normalized_counts), normalized_counts, check.names = FALSE),
          file.path(out_dir, "normalized_counts.csv"), row.names = FALSE)
write.csv(data.frame(sample = names(size_factors), size_factor = size_factors),
          file.path(out_dir, "size_factors.csv"), row.names = FALSE)
cat("\nSaved TPM, normalized counts, and size factors to", out_dir, "\n")
```

**Don't feed `normalized_counts.csv` or `tpm.csv` back into DESeq2.** DESeq2 needs the raw counts (or the full `txi` object) and does its own normalization.

Next: running DESeq2 on your data.