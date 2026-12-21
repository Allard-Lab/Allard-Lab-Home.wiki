## [[Home]]
* [[Rotation student onboarding]]

<details>
  <summary>How-To's</summary>
  <blockquote>

  * [[Connect to research.files]]
  * [[Set up scratch folder on O2]]
  * [[Transferring files around]]
  * [[Quick CLI Guide]]
    
  </blockquote>
</details>

## Allard Lab Pipelines
* [[00 Bioinformatics Set-Up]]
    * [[00a Install conda (only once)]]
### Transcriptome Assembly
* [[Workflow Overview]]
    * [[Assessing Library Type]]
    * [[Checking Library Strandedness]]
* [[01 Transcriptomics Env Setup]]
* [[02 Trim Adapters & QC]]
    * [[Evaluate QC Results]]
    * [[02 basic scripts]]
* [[03a Remove Contamination]]
* [[03b Remove rRNA]]
* [[03c Normalize Reads]]
* [[04 Trinity]]
* [[04 EvidentialGene]]
* [[05 Functional Annotation]]
    * [[05a Setup (only once)]]
    * [[05b Interpreting Functional Annotations]]

#### Rescue Assembly
* [[03c (Rescue) Pre-Normalize Reads]]
* [[04a (Rescue) EvidentialGene ]]
* [[04b (Rescue) Assembly]]

### Augmenting Genome with Txm Data
* [[UTR Extension]]
    * [[UTR Extension Pipeline Usage]]
    * [[Organelle Genome Annotation]]
* [[Hybrid Genome-Txm Assembly]]
    * [[Hybrid Genome Txm Pipeline Usage]]
    * [[Manual Txm Promotion]]

### Single-Cell Transcriptomics
* [[Getting Started with scRNAseq]]
* [[Mapping Reads with CellRanger]]

### Spatial Transcriptomics

## Data Analysis
### Read Alignment & Quantification
* [[Intro to Read Alignment]]
    * [[Effect of Reference Quality]]
* [[Align Reads to Genome Reference]]
    * [[Map Reads to Genome (basic scripts)]]
    * [[STAR Txm Reference]]
    * [[Automated mapping comparison]]
* [[Quantify Transcripts (Txm Reference)]]
    * [[kallisto vs. salmon]]

### Differential Expression Analysis
* [[Intro to DE Analysis]]
* [[Make the Transcript-to-Gene (t2g) File]]
* [[Differential Expression Workflow]]
    * [[Read in Count Data]]
    * [[Calculate TPM and Fold-Change]]
    * [[DESeq Analysis in R]]

## Bioinformatics Background
### Using the Cluster
<details>
  <summary>HMS O2 Cluster</summary>
  <blockquote>

  * [[Introduction to O2]]
  * [[Install conda on O2]]
  * [[Automated O2 Login]]
  * [[O2 Helper Functions]]
  * [[Connect to research.files]]
  * [[Transferring files around]]
  * [[Quick CLI Guide]]
  * [[Changing permissions on O2]]
    
  </blockquote>
</details>

<details>
  <summary>Slurm</summary>
  <blockquote>

  * [[Intro to Slurm]]
  * [[Writing & Submitting Jobs to Slurm]]
  * [[Optimizing Job Scheduling on O2]]
    
  </blockquote>
</details>

### Programming Languages
<details>
  <summary>R</summary>
  <blockquote>

  * [[Install R & RStudio]]
  * [[Intro to R & RStudio]]
  * [[Plotting in R]]
  * [[Writing Functions in R]]
    
  </blockquote>
</details>

<details>
  <summary>Python</summary>
  <blockquote>

  * [[Install Miniconda & Jupyter Notebook]]
  * [[Using Jupyter Notebook on O2]]
    
  </blockquote>
</details>