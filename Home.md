# Welcome to the Allard Lab wiki!
>Please note, these are *living docs*, which means they might be a work-in-progress, not always up-to-date, and sometimes broken (especially links). [[Red links]] are pages that are planned, but do not exist yet. 

## General Info
Our primary lab space is located in 511 on the 5th floor of SGM. 

We have joint lab meetings with the Wolfson Lab on **Thursdays at 9:15am**. 

We hold Journal Clubs on the **third Wednesday** of each month **at 1pm**. 

We hold an optional **Tank Meeting** all other **Wednesdays at 1pm**, where we talk about animal care - you should attend these meetings if you actively use live animals, otherwise you do not need to attend. 

### Useful Links
* GitHub: https://github.com/Allard-Lab
* Dropbox: https://www.dropbox.com/home/Allard%20Lab
* Slack: https://allardlab.slack.com
* Labsuit: https://www.app.labsuit.com/
* For new lab members: [[Rotation Student Onboarding]]


## Allard Lab Pipelines
Here you will find the docs for all the transcriptomics-related workflows and pipelines used by the Allard Lab at HMS. 

All of these instructions are specific to HMS's server O2. For other use cases, adjust accordingly. 

### Transcriptome Assembly
* [[Workflow Overview]]
* [[00 Install conda]]
* [[01 Transcriptomics Setup]]
* [[02 Trim Adapters & QC]]
    * [[Evaluate QC Results]]
    * [[02 basic scripts]]
* [[03a Remove Contamination]]
* [[03b Remove rRNA]]
* [[03c Normalize Reads]]
* [[04 Trinity]]
* [[04 EvidentialGene]]
* [[05 Annotation]]
    * [[05a Setup (only once)]]

#### Rescue Assembly
* [[03c (Rescue) Pre-Normalize Reads]]
* [[04a (Rescue) EvidentialGene ]]
* [[04b (Rescue) Assembly]]

### Single-Cell Transcriptomics
* [[Getting Started with scRNAseq]]
* [[Mapping Reads with CellRanger]]

### Spatial Transcriptomics

## Data Analysis
### Differential Expression Analysis
* [[Intro to Aligners]]
* [[01 Map Reads to Reference]]
* [[02 Differential Expression with DESeq]]

## Bioinformatics Background
### Using the Cluster
<details>
  <summary>HMS O2 Cluster</summary>
  <blockquote>

  * [[Introduction to O2]]
  * [[Install conda on O2]]
  * [[Automated O2 Login]]
  * [[O2 Helper Functions]]
  * [[Set up research.files]]
  * [[Transferring files to and from O2]]
    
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