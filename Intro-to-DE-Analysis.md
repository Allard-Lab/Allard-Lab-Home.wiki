> [!WARNING]
> This page is under construction. Recommendations may change.

This page covers **gene-level differential expression in bulk RNA-seq with biological replicates**.

Differential expression analysis asks: **How much does expression change between conditions, and how certain are we about that change?** Sometimes you start with a gene of interest. More often, you test thousands of genes to find candidates worth following up. In either case, define the comparison first: treated versus control, change from baseline, or whether the treatment effect differs between time points.

## How do we compare gene expression levels?

| Measure | What it tells you | What isn't accounted for, and why does it matter? | When to use it |
| --- | --- | --- | --- |
| **Raw counts** | How many sequenced reads or fragments were assigned to a gene. | **Library size:** A deeper library tends to yield more counts for the same gene even if its share of the RNA pool hasn't changed. **Gene length:** At the same number of RNA molecules, longer transcripts tend to yield more fragments than shorter ones. | Input to count-based workflows. Don't compare raw counts across samples without accounting for library size and composition. |
| **CPM (counts per million)** | A gene's count divided by the library size, multiplied by one million. | **Gene length:** At the same number of RNA molecules, longer transcripts still tend to have higher CPM. **Library composition:** If a few transcripts take up a larger share of the library, basic CPM can fall for other genes even if their RNA amounts haven't changed. | Useful for exploring count data and filtering low-expression genes. Some workflows calculate CPM using effective library sizes to account for composition. |
| **TPM (transcripts per million)** | A gene's share of the measured RNA pool after adjusting counts for length. TPM sums to one million within each sample. | **Absolute RNA amounts:** TPM accounts for sequencing depth and feature length, but its denominator depends on the sample's RNA composition. A gene's TPM can fall even if its RNA amount stays the same. If all RNA amounts double together, TPM stays the same. | Useful for describing relative abundance. Don't interpret a TPM change alone as a change in the number of RNA molecules. |

**What can a TPM comparison miss?** Imagine two bulk samples containing RNA from ten equally long genes. In the control sample, each gene has 100 RNA molecules. In the treated sample, nine genes still have 100 molecules each, but the tenth jumps to 1,100. The total rises from 1,000 to 2,000. Each unchanged gene goes from **100,000 TPM to 50,000 TPM**. Its share really did halve, but the number of molecules did not. Sequencing more deeply would measure the shares more precisely; it wouldn't resolve the difference between share and amount.

When comparing the **same gene** across samples, a fixed gene length doesn't by itself create a fold change. That doesn't eliminate the effect of the TPM denominator, which depends on the whole sample. Also, a shift in isoform usage can change the gene's effective length. If you quantified transcripts with Salmon or kallisto, use the original quantification files and follow the [`tximport` workflow](https://bioconductor.org/packages/release/bioc/vignettes/tximport/inst/doc/tximport.html) for your chosen method. Don't round a TPM matrix and pass it off as raw counts.

### Relative abundance vs. differential expression

**TPM describes what's in a sample.** It adjusts for feature length and expresses each gene or transcript as a share of the measured RNA pool. You can calculate TPM for a single sample, but it doesn't tell you how much variation to expect across biological replicates.

**Differential expression analysis estimates a change between conditions and tests how well the data support it.** A workflow such as DESeq2, edgeR, or limma-voom accounts for differences between libraries, models variability across replicates, and estimates the effect of a condition. It can also account for features of the study design, such as pairing or batch. A TPM fold change compares two relative abundances; by itself, it isn't a statistical test.

**What is TPM good for?**

- **Describing relative abundance within a sample.** For example: “Which genes are among the most abundant in this library?” Length adjustment makes TPM more informative than raw counts for this question because longer transcripts tend to generate more fragments per molecule.
- **Making descriptive plots.** Plotting TPM for a gene across samples can show whether it takes up a larger or smaller share of the measured RNA pool. Show individual replicates and label the axis as TPM so readers know they're looking at relative abundance.
- **Presenting abundance alongside DE results.** TPM can give readers a sense of whether a gene is low or high in relative abundance, while the DE results report the estimated change and the statistical evidence for it.

## Differential expression

A TPM plot might show that a gene takes up a larger share of the RNA pool in treated samples. A DE workflow asks a different question: **How large is the estimated treatment effect relative to the normalization reference, and how much evidence do the replicates provide for it?**

Before choosing a method, define the **contrast** you want to test. “Treated vs. control” is a different question from “Does the treatment effect change over time?” Identify the independent biological replicates and decide whether the model needs to account for pairing, batch, or other features of the experiment. No method can distinguish a treatment effect from a batch effect if all treated samples were processed in one batch and all controls in another.

For a genome-wide analysis, report **effect sizes** (usually log₂ fold changes) alongside **false-discovery-rate-adjusted p-values**. A small adjusted p-value doesn't mean the effect is large or biologically important, and a large estimated fold change can still be uncertain.

### Which differential expression method should I use?

DESeq2, edgeR, and limma-voom all start from count data, but they model variability differently. All three can handle multifactor designs, so the choice usually comes down to which workflow best fits the experiment.

| Method | How it works | Pros | Cons / things to watch for |
| --- | --- | --- | --- |
| **DESeq2** | Uses median-of-ratios normalization by default and fits a negative-binomial model to counts. It borrows information across genes to stabilize dispersion estimates. | A straightforward starting point for replicated bulk RNA-seq. Optional log₂ fold-change shrinkage helps with reporting or ranking genes whose effect estimates are noisy. | If many genes change in the same direction, the default normalization reference can shift. Shrinkage won't fix a misleading reference. |
| **edgeR** | A common workflow uses TMM normalization, which trims extreme expression values and log ratios when estimating sample scaling factors. It fits negative-binomial models and uses quasi-likelihood tests. | The quasi-likelihood framework accounts for uncertainty in variability estimates, which is useful when biological replication is limited. | Choose a low-expression filter that fits the design. Quasi-likelihood testing can't make up for missing biological replicates. |
| **limma-voom** | Converts counts to log-CPM, estimates how variability changes with expression, and uses that trend to weight observations in limma's linear models. | Useful when you want limma's tools for contrasts, blocking, or giving noisier samples less influence. | Filter very low-expression genes and inspect the fitted mean–variance trend before relying on the weights. |

**A limitation shared by all three:** Standard workflows estimate changes relative to a normalization reference. They don't directly measure absolute RNA amounts. If all RNA amounts increase by the same factor, the relative composition stays the same, and switching methods won't reveal the increase.

**Practical starting point:** Use DESeq2 for a straightforward replicated design, consider edgeR if you want quasi-likelihood testing, and consider limma-voom if its weighting or blocking tools fit your design. If you expect widespread changes in the same direction, think about what can serve as a stable normalization reference before choosing a package.

### What DESeq2 does

1. **Estimate how much to scale each sample.** The default median-of-ratios method takes the geometric mean of each eligible gene's counts across samples to make a reference. It divides each sample's counts by those gene-specific reference values and takes the median of the ratios. In the toy example above, with equal sequencing depth, the nine unchanged genes are expected to get half as many reads in the treated sample. They set the treated-to-control size-factor ratio at 0.5. After scaling, the nine genes show no change and the tenth shows an elevenfold increase. The abundant gene gets one vote in the median, not one vote per read.
2. **Fit the model to the counts.** DESeq2 uses the size factors in a negative-binomial regression rather than treating scaled counts as new observations. It estimates how much each gene varies beyond sampling noise and borrows information across genes to stabilize that estimate. It then tests the contrast you specify. For example, in a paired experiment, `~ donor + condition` estimates the condition effect while accounting for baseline differences between donors.

### What DESeq2 assumes — and how to check it

Default normalization works when the genes used to calculate the size factors provide a stable reference overall: for example, when most are unchanged or when increases and decreases don't shift the median much. Widespread changes in one direction can move that reference. If you need to measure an absolute change in RNA amount, plan for an external reference appropriate to what you want to measure; ordinary sequencing counts alone can't establish that change.

Before interpreting a gene list:

- **Check the design.** Identify the independent biological replicates and confirm that the contrast is estimable.
- **Check the normalization.** Inspect the size factors alongside library sizes, look for samples dominated by a few genes, and plot raw and normalized counts for genes you independently expect to be stable. These checks can flag normalization problems, but they can't establish that total RNA amounts stayed constant.
- **Report effect size and statistical evidence.** Show log₂ fold changes alongside false-discovery-rate-adjusted p-values. A small adjusted p-value doesn't make an effect large or biologically important.

## Further reading

- [Zhao, Ye & Stanton (2020)](https://pmc.ncbi.nlm.nih.gov/articles/PMC7373998/) — Why TPM comparisons can be misleading when RNA composition differs.
- [Wang et al. (2024)](https://www.nature.com/articles/s41467-024-50420-y) — A multi-center benchmark comparing TPM, TMM, DESeq2 normalization, and other approaches.
- [Love, Huber & Anders (2014)](https://doi.org/10.1186/s13059-014-0550-8) and the [DESeq2 vignette](https://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html) — The count model, size factors, and practical diagnostics.
- [Chen et al. (2025)](https://doi.org/10.1093/nar/gkaf018) and [Law et al. (2014)](https://doi.org/10.1186/gb-2014-15-2-r29) — How edgeR's quasi-likelihood workflow and limma-voom handle variability.
- [Lovén et al. (2012)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3505597/) — An example of how the normalization reference can change the biological interpretation.