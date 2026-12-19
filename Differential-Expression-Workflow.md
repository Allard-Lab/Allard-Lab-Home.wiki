## Bulk RNA-seq workflow: from mapping to results

Choose **one quantification route** for all samples in a differential expression analysis. The genome route aligns reads with STAR and then counts fragments or reads assigned to genes. The transcriptome route uses kallisto or Salmon to estimate transcript abundance, then summarizes those estimates to genes in R.

```mermaid
flowchart TD
    A["Sequencing reads<br/>(FASTQ)"]

    SS1["Generate sample sheet template<br/>from kallisto/ directory"] --> SS2["Fill in annotations and include flag<br/>save as raw_data/sample_sheet.txt"]

    A --> B["Genome route:<br/>align with STAR"]
    B --> C["featureCounts<br/>(matching annotation)"]
    B -.-> D["Optional: STAR GeneCounts<br/>(ReadsPerGene.out.tab)"]
    C --> E["STAR import script:<br/>star_rawcounts.csv + star_gene_lengths.csv"]
    D --> F["STAR import script:<br/>star_rawcounts.csv (counts only)"]

    A --> G["Transcriptome route:<br/>kallisto or Salmon"]
    G --> H["abundance.h5 or quant.sf"]
    H --> I["kallisto/Salmon import script:<br/>tximport, saves txi object (.rds)"]

    SS2 -.-> E
    SS2 -.-> F
    SS2 -.-> I

    E --> J["TPM from counts and gene lengths<br/>(featureCounts-derived TPM)"]
    I --> K["Gene-level TPM from<br/>the txi abundance matrix"]
    J --> N["Relative abundance:<br/>tables and plots"]
    K --> N

    E --> L["DESeqDataSetFromMatrix"]
    F --> L
    I --> M["DESeqDataSetFromTximport<br/>(full txi object)"]
    SS2 -.-> L
    SS2 -.-> M
    L --> P["Fit DESeq2 model,<br/>extract named contrast"]
    M --> P
    P --> Q["Log2 fold changes,<br/>adjusted p-values, diagnostics"]

    classDef input fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef genome fill:#dbeafe,stroke:#2563eb,color:#111827;
    classDef transcriptome fill:#ffedd5,stroke:#ea580c,color:#111827;
    classDef sheet fill:#fef9c3,stroke:#ca8a04,color:#111827;
    classDef tpm fill:#dcfce7,stroke:#16a34a,color:#111827;
    classDef deseq fill:#ede9fe,stroke:#7c3aed,color:#111827;

    class A input;
    class B,C,D,E,F genome;
    class G,H,I transcriptome;
    class SS1,SS2 sheet;
    class J,K,N tpm;
    class L,M,P,Q deseq;
```

**Legend:** ⬜ raw input · 🟦 genome route (STAR) · 🟧 transcriptome route (kallisto/Salmon) · 🟨 sample sheet · 🟩 TPM (relative abundance) · 🟪 DESeq2 (estimate and test a contrast). Dotted arrows mean the sample sheet is checked against, or defines, that step.

### Genome route: STAR → featureCounts → R

- **For TPM:** Keep the gene IDs, counts, and `Length` column from the featureCounts table. For each sample, divide each gene's count by its length, then rescale those values so they sum to one million. Calculate TPM before filtering to genes of interest, so the denominator represents the full quantified gene set. Label this output **featureCounts-derived TPM**: it uses a fixed annotation-based length for each gene, not transcript-level effective lengths.
- **For DESeq2:** Use the gene-by-sample matrix of integer counts with `DESeqDataSetFromMatrix()`. Do not divide by gene length or convert to TPM first. If using STAR's optional `ReadsPerGene.out.tab` files instead, use the column that matches the library strandedness. These files provide counts but no lengths, so TPM would require lengths from the matching annotation.

### Transcriptome route: kallisto or Salmon → tximport → R

- **For TPM:** Use `txi$abundance` after importing with a `tx2gene` map that matches the transcriptome index. This matrix already contains gene-level TPM; don't apply another length correction.
- **For DESeq2:** With `countsFromAbundance = "no"`, pass the **full** `txi` object to `DESeqDataSetFromTximport()`. This preserves the sample-specific gene length information DESeq2 uses in normalization. A CSV containing only the rounded estimated counts does not preserve that information.

### Before running DESeq2

Verify that sample IDs are unique, that every expected sample is present, and that the sample sheet is in exactly the same order as the count matrix or `txi` columns. Then specify the design and the contrast you want to test. Save TPM and DESeq2 results as separate outputs: **TPM describes relative abundance; DESeq2 estimates and tests a condition effect.**