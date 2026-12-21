When you perform any kind of sequencing ("-omics") you likely eventually want to know where those reads came from. The origin of your reads must be inferred from a reference. This is why genomes are so important - they provide the reference for all sorts of analyses, but especially for sequencing data. 

**Read alignment** compares reads to a reference to identify where in the reference they came from. While this sounds simple, there are many challenges that can arise: sequencing errors, natural biological variation, and repeated sequences can all cause mismatches between the reads and the reference. Additionally, the reference itself can potentially introduce issues itself, including assembly errors and improper or missing annotations to name a few. 

In an RNA-sequence analysis the alignment and quantification step seeks to answer two questions:
1. Where does each map read (i.e. what gene did it come from)
2. How much of each transcript is present? 

Abundances from RNA-seq can be used as a proxy for relative levels of transcription, since more abundance transcripts are also more likely to be sequenced. 

## Introduction to the programs
We typically use four programs for this purpose, depending on the application:
1. **STAR** (**S**pliced **T**ranscript **A**lignment to a **R**eference): is designed to map reads to a reference **genome** in a **splice-aware** manner. One of the major challenges of RNA-seq is that mature RNAs are composed of exons that may be separated by long introns in a genomic reference. Therefore, the aligner must be able to cross an exon-exon junction to properly align a mature RNA to a genomic reference. STAR is often considered a gold standard in this regard, and is the aligner underlying programs like CellRanger. 

2. **Bowtie**: a family of aligners that include **Bowtie 1** (an ungapped aligner) and **Bowtie 2** (a gapped aligner). It uses compact reference-indexing that makes it very efficient. Bowtie is *not splice-aware*. Even though Bowtie 2 supports gaps, it is not the same as STAR's ability to identify introns. However, if a transcript reference with exon junctions is prepared, Bowtie 2 can be used to align RNA-seq data. 

3. **kallisto**: uses *pseudoalignment** to determine which reference transcripts are compatible with a given read. This approach relies on *k-mers*, short sub-strings of sequences of a given length. Its main purpose is to quantify how much of each transcript is present, particularly when no genome reference is available. 

4. **Salmon**: is also designed for transcript abundance estimation. It evaluates alignment scores before using reads for quantification, thus using a combination of mapping evidence and a statistical model of the sequencing experiment. It also uses a *decoy-aware* approach that tries to identify reads that might otherwise be incorrectly assigned to similar transcripts. Salmon can also perform quantification on a supplied alignment. 

| Program | Main approach | Handling of mismatches and indels | Key characteristics |
|---|---|---|---|
| **STAR** | Splice-aware alignment using suffix-array seed searches, followed by seed clustering and stitching. | Exact-match seeds are stitched into alignments that can contain mismatches, indels, and splice junctions. | Aligns reads spanning exon–exon junctions to genomic DNA by allowing intron-sized gaps between aligned segments. |
| **Bowtie 2** | Seed-and-extend alignment using an FM index, followed by dynamic-programming alignment. | Allows mismatches and indels, subject to configurable alignment-score penalties and thresholds. | Accepts alignments that are “good enough” overall, provided candidate locations can be found during seeding. Supports end-to-end and local alignment; **not splice-aware**. |
| **kallisto** | Pseudoalignment using exact k-mer matches to identify compatible transcripts; default short-read index k-mer length is **31**. | Does not perform conventional mismatch- or gap-scored alignment. Errors and variants can disrupt overlapping k-mer matches, but do not necessarily prevent pseudoalignment. | Primarily estimates transcript abundance rather than producing base-by-base alignments. Uses transcript compatibility inferred from k-mer evidence. |
| **Salmon** | Transcript quantification using **selective alignment**: exact-match seeds identify candidate mappings, which are then evaluated with alignment scores. | Allows mismatches and indels, subject to scoring thresholds; still depends on finding suitable seeds. | Combines mapping evidence with statistical abundance estimation. Supports decoy-aware references to reduce incorrect assignment of reads to transcripts, and can also quantify from supplied transcript alignments. |

**Important nuance for kallisto:** k-mers absent from the index can be ignored rather than automatically causing the entire read to fail. Errors and biological variants can reduce informative exact k-mer matches and affect pseudoalignment, particularly when little matching sequence remains.


## Genome vs. transcriptome references

The reference determines both where a read can map and what its mapping means. For RNA-seq, the main distinction is between a **genome reference** and a **transcriptome reference**.

### Genome reference
A genome reference contains chromosome or scaffold sequences with exons, introns, and intergenic regions. A separate **gene annotation**, usually in GTF or GFF format, describes the coordinates and relationships of genes, transcripts, and exons.

Because mature RNA has undergone splicing, a read spanning an exon–exon junction corresponds to two genomic regions separated by an intron. A splice-aware aligner such as **STAR** can align the two parts of the read across that gap.

Genome alignment preserves genomic context and can provide evidence for splice junctions that are absent from the annotation. However, finding a read's genomic location does not necessarily identify the transcript that produced it because that gene may produce multiple isoforms. 


### Transcriptome reference
A transcriptome reference contains sequences of individual transcript models. For a typical mature, spliced transcript, the exons are already joined together, so a read spanning an exon–exon junction can match a continuous reference sequence.

Different transcript isoforms from the same gene appear as separate reference entries, even when they share much of their sequence. Transcript references can include untranslated regions as well as coding sequence. They can also include noncoding transcripts.

**Salmon** and **kallisto** typically quantify against transcriptome references. **Bowtie 2** can also align reads to transcript sequences without needing splice-aware alignment.

The main limitation is dependence on the supplied transcript models: a transcript that is absent from the reference cannot be explicitly quantified as that transcript. Reads from missing transcripts may remain unmapped or be assigned to similar reference transcripts.

**Salmon** can include genomic sequences as **decoys** alongside transcript sequences. These provide competing mapping targets that help prevent incorrect transcript assignments; they are not additional transcripts whose expression is being estimated.

## Multimapping and shared exons
A read is not always specific to one reference sequence. Two related forms of ambiguity are especially important.

### Genomic multimapping
A read **multimaps** when it has plausible alignments to more than one reference location. In a genome reference, this can happen because of repetitive sequences, closely related genes, or pseudogenes.

For example, a read from a sequence shared by two genes may align equally well to both. Its sequence alone may not reveal which gene produced it.

### Transcript ambiguity from shared exons
Different transcript isoforms of the same gene often share exons. A read from a shared exon can therefore be compatible with multiple transcripts, even if it maps to only one genomic location.

Consider a simplified gene with two transcript isoforms:

    Genome:       [Exon 1]---[Exon 2]---[Exon 3]
    Transcript A: [Exon 1][Exon 2][Exon 3]
    Transcript B: [Exon 1]        [Exon 3]

Assuming these sequences are otherwise unique:
- A read entirely within **Exon 1** or **Exon 3** is compatible with both transcripts.
- A read within **Exon 2** supports Transcript A.
- A read spanning the **Exon 1–Exon 3 junction** supports Transcript B.
- A read spanning the **Exon 1–Exon 2 junction** supports Transcript A.


### How quantification tools handle ambiguity
Salmon and kallisto use evidence across the dataset to estimate transcript abundances rather than requiring every read to identify one transcript uniquely. Reads compatible with multiple transcripts contribute to statistical estimates alongside more discriminating evidence.

These estimates do not establish the true origin of every ambiguous read. If two transcripts are indistinguishable given the observed fragments, their individual abundances cannot be reliably resolved from those data alone.

Ambiguity among isoforms of the same gene is often less problematic for **gene-level expression**, because those isoforms contribute to the same gene total. Ambiguity between different genes remains a separate challenge.

