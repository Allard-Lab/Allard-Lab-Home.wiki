Our bulk RNA-seq workflow uses two complementary approaches, **TPM** and **DESeq2**, which answer different questions.

| If your question is... | Use | Example |
| --- | --- | --- |
| Which genes are abundant in this sample, relative to the others? | **TPM** | You collected a focal sample with a specific trait in mind and want to know whether a gene of interest (e.g., a fluorescent protein) is expressed, and how highly. |
| Which genes differ between conditions, and how confident are we? | **DESeq2** | You expect differences between your samples but aren't yet sure what to focus on (e.g., a developmental series). DESeq2 requires biological replicates. |

TPM describes what's in a sample. DESeq2 estimates a change between conditions and tests how well the data support it. Most projects use both, but they are separate outputs rather than consecutive steps.

## How the workflow is organized

1. **Quantify reads.** Choose one route for all samples in an analysis: align with STAR and count with featureCounts, or estimate transcript abundance with kallisto or Salmon.
2. **Make a sample sheet.** One row per sample, recording its annotations and whether it is included in the analysis.
3. **Import into R.** Bring the counts into R and check them against the sample sheet.
4. **Calculate TPM** for questions about relative abundance.
5. **Run DESeq2** for questions about differences between conditions.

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

**Legend:** 
* ⬜ raw input
* 🟦 genome route (STAR)
* 🟧 transcriptome route (kallisto/Salmon)
* 🟨 sample sheet
* 🟩 TPM (relative abundance)
* 🟪 DESeq2 (estimate and test a contrast). 

Dotted arrows mean the sample sheet is checked against, or defines, that step.

## How to use this guide

To interpret DESeq2's output, you need a solid grasp of TPM and fold change. This guide therefore starts by calculating TPM, fold change, and DESeq2's normalization step by hand, so you can see what each number means. Once you understand those, you'll use DESeq2 itself, which handles the variability estimates and statistical tests. Those steps are covered in the later pages, but you won't calculate them by hand.

Next: [How do we compare gene expression levels?](link)