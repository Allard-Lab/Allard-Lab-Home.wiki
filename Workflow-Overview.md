# Which Transcriptome Assembly Steps Should I Include?
Depending on your sequencing and library prep approach, you may want to include or skip certain steps in the de novo transcriptome assembly workflow. 

1. If your library used **polyA selection** and your sequencing depth is **standard** (30-100 million reads **total** across **all replicates**), then you can simply dump your trimmed (and optionally cleaned) reads into Trinity and create your assembly using a [[Trinity-Only approach | 04 Trinity-Only]].
    - *Tip:* if you want an easy way to count reads, [add a helper function to your o2 account](https://github.com/Allard-Lab/utils/blob/main/O2_helper_functions.md). 
2. If you tried a Trinity-only assembly and you have too many transcripts (>3x your genome size), then you may want to consider using the [EvidentialGene](http://arthropods.eugenes.org/EvidentialGene/) workflow to reduce redundancy.
3. If you used an **rRNA depletion** library prep, such as the [Zymo-Seq RiboFree Total RNA Library Kit](https://www.zymoresearch.com/products/zymo-seq-ribofree-total-rna-library-kit?srsltid=AfmBOoqZHq-kJxrHBjePcmQcXmS-ad5uzYjRvtt0Wi3cpjcEDxnw1fGT), then you should strongly consider [evaluating the rRNA content](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Remove%20rRNA.md) of your reads and removing any remaining rRNA before assembly. 
4. Regardless of your library preparation method, if you have **high sequencing depth**, you might consider using [pre-normalization](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Pre-Normalization.md) to reduce read depth prior to assembly.
5. If you have **high sequencing depth**, but you are worried about losing rare trancripts with standard methods of addressing that challenge, consider using the [Rescue Assembly Pipeline](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Rescue%20Assembly.md).

## Optional steps: 
- [Identify and remove contamination](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Remove%20Contamination.md) from your reads.
  - This step uses [Kraken2](https://github.com/DerrickWood/kraken2) to characterize which organism your reads came from based on kmer databases.
  - The kmer databases and taxonomy are already downloaded to O2.
  - You can run Kraken2 to analyze contamination without actually removing any reads.
 
- [Identify and remove rRNA](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Remove%20rRNA.md) from your reads.
  - This should only be necessary for projects that used rRNA depletion library prep as opposed to polyA selection.
  - rRNA greatly reduces the efficiency and accuracy of de novo assemblers, especially Trinity
 
- [Pre-normalize your reads](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Pre-Normalization.md) using custom settings and programs.
  - Trinity automatically includes a step that normalizes reads at 200x coverage. Even if you are using a pure [Trinity assembly](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/trinity_only.md), you might decide to normalize your reads with a different settings using Trinity's algorithm, or with a different program called BBNorm. 
 
## Assembly Workflows
### Pure Trinity Assembly
Using [Trinity](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/trinity_only.md) to assemble your de novo transcriptome will be the simplest approach and will work very well in most straight-forward cases. If you have 30-100 million reads across all your samples, try this approach first. If your resulting assembly has 1.5-2.5x the number of transcripts compared to the number of genes your organism has, then you're golden. For reference, most Eukaryotes do not have more than 30,000 genes.
1. [Trim adapters and QC](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Trim%20Adapters%20and%20QC.md)
2. Perform any optional steps, like [cleaning](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Remove%20Contamination.md), [rRNA removal](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Remove%20rRNA.md), and/or [prenormalization](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Pre-Normalization.md)
3. Run [Trinity](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/trinity_only.md)

### EvidentialGene
[EvidentialGene](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20EvidentialGene.md) was developed to produce high quality, accurate gene sets from transcriptome data by combining multiple assemblies from different de novo assembly programs. Briefly, the program uses evidence from all the input assemblies in addition to standard protein databases to score the liklihood that transcripts are legitimate. In my experience, when my Trinity-only assemblies are too large, EvidentialGene consistently produces assemblies that are smaller and have less redundancy. An additional benefit of EvidentialGene is that it produces `.mrna`, `.cds`, and `.aa` files for all your transcripts, which can be useful for downstream uses.
1. [Trim adapters and QC](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Trim%20Adapters%20and%20QC.md)
2. Perform any optional steps, like [cleaning](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Remove%20Contamination.md), [rRNA removal](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Remove%20rRNA.md), and/or [prenormalization](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Pre-Normalization.md)
3. Follow the [EvidentialGene Workflow](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20EvidentialGene.md), which includes:
   1. Running your chosen assemblers in parallel (this pipeline runs rnaSPAdes, RNABloom, and Trinity by default)
   2. Running EvidentialGene

### Custom "Rescue" Assembly 
The [Rescue Assembly Pipeline](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Rescue%20Assembly.md) was designed to address the challenges of **high sequencing depth**, while also **preserving rare transcripts**. It is especially effective for oragnisms that seem to have **high heterozygosity** and **highly redundant genomes**, like sea slugs.
1. [Trim adapters and QC](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Trim%20Adapters%20and%20QC.md)
2. Perform optional [cleaning](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Remove%20Contamination.md) step, if desired
3. Perform [rRNA removal](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Remove%20rRNA.md) (*highly* suggested)
4. This workflow requires [prenormalization](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/Pre-normalization%20for%20Rescue%20Assembly) at multiple settings with both programs.
5. Follow the [EvidentialGene Workflow](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20EvidentialGene.md) for each pre-normalization set, which includes:
   1. Running your chosen assemblers in parallel (this pipeline runs rnaSPAdes, RNABloom, and Trinity by default)
   2. Running EvidentialGene
6. Run the [final rescue assembly script](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Rescue%20Assembly.md) on multiple EvidentialGene assemblies to generate the final transcriptome