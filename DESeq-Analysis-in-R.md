

```R
# raw_counts: numeric matrix, genes in rows and samples in columns.
# Teaching implementation of DESeq2's default "ratio" estimator.
stopifnot(is.matrix(raw_counts), is.numeric(raw_counts),
          all(is.finite(raw_counts)), all(raw_counts >= 0))

eligible <- rowSums(raw_counts == 0) == 0
if (!any(eligible)) {
  stop("No gene has a positive count in every sample; the default ratio method cannot be used.")
}

log_counts <- log(raw_counts[eligible, , drop = FALSE])
log_reference <- rowMeans(log_counts)
log_ratios <- sweep(log_counts, 1, log_reference, FUN = "-")

size_factors <- exp(apply(log_ratios, 2, median))
normalized_counts <- sweep(raw_counts, 2, size_factors, FUN = "/")

# Check against DESeq2 using the exact same input matrix.
stopifnot(isTRUE(all.equal(
  size_factors,
  DESeq2::estimateSizeFactorsForMatrix(raw_counts, type = "ratio")
)))