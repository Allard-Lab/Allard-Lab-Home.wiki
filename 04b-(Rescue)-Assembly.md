# Rare Transcript Rescue Transcriptome Assembly Pipeline
The "Rescue Assembly" pipeline was designed to address the challenges of **high sequencing depth**, while also **preserving rare transcripts**. It is especially effective for oragnisms that seem to have **high heterozygosity** and **highly redundant genomes**, like sea slugs.

## Workflow Overview
This workflow involves the following steps:
1. [Trim adapters and QC](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/02%20Trim%20Adapters%20and%20QC.md)
2. Perform optional [cleaning](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/03a%20Remove%20Contamination.md) step, if desired
3. Perform [rRNA removal](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/03b%20Remove%20rRNA.md) (*highly* suggested)
4. This workflow requires [prenormalization](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/rescue_assembly/03%20Pre-Normalization%20for%20the%20Rescue%20Assembly.md) at multiple coverage settings with both programs.
5. Follow the [EvidentialGene Workflow](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/rescue_assembly/04%20EvidentialGene%20for%20Rescue%20Assembly.md) for each pre-normalization set, which includes:
   1. Running your chosen assemblers in parallel (this pipeline runs rnaSPAdes, RNABloom, and Trinity by default)
   2. Running EvidentialGene
6. Run the [final rescue assembly script](#Final-Rescue-Assembly-Script) on multiple EvidentialGene assemblies to generate the final transcriptome

## Final Rescue Assembly Script
This is the final step of the rescue assembly. This script is designed to recieve multiple inputs from BBNorm and Trinity pre-normalization at different depths. The idea is that you start with a transcriptome generated from low-depth normalization (ideally performed by BBNorm) and then you check those transcripts against a transcriptome generated from Trinity and/or with higher depth and only replace or add high confidence transcripts.  

Conceptually, the the pipeline recovers transcripts that are present in your RNA-seq data but were missed by the base EvidentialGene assembly. This happens because rare transcripts — those expressed at very low levels — are often filtered out during normalization or assembly at one coverage depth but captured at another. The pipeline systematically identifies these missing transcripts across multiple normalization conditions and adds them back into your final assembly.

You will need to copy this file and edit all the variables for your project. Save it as `rescue_config.sh`. 

```bash
# rescue_config_TEMPLATE.sh
# ======================================================================
# Allard Lab - Rare Transcript Rescue Pipeline - Project Configuration
# Copy this template to your working directory, fill in your paths, and run:
#
#   bash /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/prenorm_rescue/run_rescue_pipeline.sh \
#       rescue_config.sh
# ======================================================================

# ── Output ────────────────────────────────────────────────────────────────────
# Where the rescue pipeline writes all final results
OUTPUT_DIR="/path/to/your/rescue_output"

# ── Scratch ───────────────────────────────────────────────────────────────────
# Where large intermediate files are written (PAF alignments, protein subsets,
# minimap2 working files). Kept for 30 days then auto-deleted.
# Recommended: /n/scratch/users/${USER:0:1}/${USER}
SCRATCH_DIR="/n/scratch/users/${USER:0:1}/${USER}"

# ── Species / sample name ─────────────────────────────────────────────────────
# Short prefix prepended to all final transcript IDs
# e.g. "Bp" -> Bp_0000001, Bp_0000002 ...
ASSEMBLY_PREFIX="Bp"

# ── EvidentialGene okayset directories ───────────────────────────────────────
# Each must contain okayset/combined_assemblies.okay.{mrna,cds,aa}
EVG_BB30="/path/to/bbnorm30/evigene/output"
EVG_BB100="/path/to/bbnorm100/evigene/output"
EVG_TR30="/path/to/trinity30/evigene/output"

# Pool C (trinity100) - optional, comment/uncomment as needed
EVG_TR100="/path/to/trinity100/evigene/output"

# ── Cleaned reads ─────────────────────────────────────────────────────────────
# Directory containing pre-normalization cleaned reads for Salmon TPM.
# Leave blank to skip TPM quantification.
# Supported naming: *_filtered_R1.fastq.gz, *_R1.fastq.gz, *_val_1.fq.gz etc.
CLEANED_READS_DIR=""

# ── DIAMOND databases ─────────────────────────────────────────────────────────
# Three databases serve different purposes - each can be set independently.
# Leave any blank to skip that step.
#
# Annotation: used to annotate rescued transcripts (Pool A5/B5/C7)
#   Recommended: sprot.dmnd - manually curated, interpretable hits
DIAMOND_DB_ANNOTATION="/n/data1/hms/cellbio/allard/lab/databases/mollusca_annotation/diamond/sprot.dmnd"

# Rescue: used to rescue TPM-failed sequences that have protein evidence
#   Recommended: uniprot.dmnd - broadest coverage for molluscs
DIAMOND_DB_RESCUE="/n/data1/hms/cellbio/allard/lab/databases/mollusca_annotation/diamond/uniprot_trembl.dmnd"

# Chimera: used to detect chimeric B0 replacement sequences via dual-hit
#   Recommended: sprot.dmnd now; switch to uniref90_metazoa.dmnd when built
DIAMOND_DB_CHIMERA="/n/data1/hms/cellbio/allard/lab/databases/mollusca_annotation/diamond/sprot.dmnd"

# ── Resume / restart ──────────────────────────────────────────────────────────
# Resume from a specific step after a failure (0 = full run from scratch)
#   0=precompute  1=pool_a  2=pool_b  3=pool_c  4=dedup  5=final
START_FROM=0

# ========================================================================
# SLURM SETTINGS - only adjust if jobs fail with OOM or timeout
# =======================================================================
THREADS=12

#             partition              time        memory
S0_PARTITION="priority"; S0_TIME="00:05:00";  S0_MEM="500M"   #precompute
S1_PARTITION="short";    S1_TIME="5:00:00";   S1_MEM="16G"    # pool_a
S2_PARTITION="short";    S2_TIME="12:00:00";  S2_MEM="16G"    # pool_b
S3_PARTITION="short";    S3_TIME="12:00:00";  S3_MEM="16G"    # pool_c
S4_PARTITION="priority"; S4_TIME="00:10:00";  S4_MEM="1G"     # dedup
S5_PARTITION="short";    S5_TIME="03:00:00";  S5_MEM="24G"    # final

# ======================================================================
# BIOLOGY THRESHOLDS - safe defaults, only change if you have a reason
# ======================================================================
A_MIN_LEN=250;   B_MIN_LEN=250;   C_MIN_LEN=250     # min. CDS len (bp)
A_MIN_TPM=0.001; B_MIN_TPM=0.001; C_MIN_TPM=0.001   # min. expression
B1B_ID="0.99";   B1B_COV="0.95"             # near-identity threshold
MIN_COV="0.80";  MIN_ID="0.85"              # minimap2 present threshold
DIAMOND_EVALUE="1e-5"                       # DIAMOND e-value cutoff
```

When your script is ready, you can run the assembly using the `run_rescue_pipeline.sh` script in the `/n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/prenorm_rescue` directory:

```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/prenorm_rescue/run_rescue_pipeline.sh rescue_config.sh
```
When you run the `run_rescue_pipeline.sh` the script uses your settings to generate the "run" config file used for the assembly. This file will be saved in the output dir and will be used to help the script resume if needed. 

You should see some output showing all the setting for your run and confirming that your jobs were submitted. Make sure all the setting are correct. 

### Resuming After Failure

If any step fails, fix the issue and resume from the failed step using
--start-from:

  bash run_rescue_pipeline.sh rescue_config.sh --start-from 2

Steps:  0=precompute  1=pool_a  2=pool_b  3=pool_c  4=dedup  5=final

You can also set START_FROM in your rescue_config.sh before running.


### Example

The following example shows a complete run for Elysia clarki:

`bash /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/prenorm_rescue/run_rescue_pipeline.sh rescue_config.sh`

Example rescue_config.sh for Elysia clarki:

```
  OUTPUT_DIR="/n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/rescue_assembly"
  SCRATCH_DIR="/n/scratch/users/e/els8255"
  ASSEMBLY_PREFIX="Ecl"
  EVG_BB30="/n/data1/.../normalized/bbnorm30/evigene/output_evigene"
  EVG_BB100="/n/data1/.../normalized/bbnorm100/evigene/output_evigene"
  EVG_TR30="/n/data1/.../normalized/trinity_norm30/evigene/output_evigene"
  EVG_TR100="/n/data1/.../normalized/trinity_norm100/evigene/output_evigene"
  CLEANED_READS_DIR="/n/data1/.../rrna_assess/rrna_removed"
  DIAMOND_DB_ANNOTATION="/n/data1/hms/cellbio/allard/lab/databases/mollusca_annotation/diamond/sprot.dmnd"
  DIAMOND_DB_RESCUE="/n/data1/hms/cellbio/allard/lab/databases/mollusca_annotation/diamond/uniprot_trembl.dmnd"
  DIAMOND_DB_CHIMERA="/n/data1/hms/cellbio/allard/lab/databases/mollusca_annotation/diamond/sprot.dmnd"
```

Expected output size transcriptome:
- ~80k–600k sequences before rescue (per input transcriptome)
- +10–20% sequences after rescue

## More Deets

### Detailed Pipeline Steps
**Step 0: Precompute**
Indexes the base assembly (bbnorm30 okayset) and builds the data structures needed by all downstream steps. Specifically:
  - Builds CDS length tables for all four normalization conditions
  - Extracts the IDs of bbnorm30 "main" class transcripts (evgclass=main)
  - Extracts the bbnorm30 noclass/althi CDS sequences for use in Pool B B0

**Step 1: Pool A (bbnorm100 rescue)**
Identifies transcripts in the bbnorm100 okayset that are not already represented in the bbnorm30 base assembly. A transcript is considered "absent" if it does not align to any bbnorm30 CDS above the minimum coverage and identity thresholds (MIN_COV, MIN_ID).

Survivors pass four sequential filters:
- A1: Absent from bbnorm30 (minimap2 alignment)
- A2: Minimum CDS length (A_MIN_LEN, default 250 bp)
- A3: Must have an ORF signal (complete, partial5, partial3 — no-ORF removed)
- A4: Minimum expression (TPM > A_MIN_TPM using Salmon against cleaned reads)
      If no reads are provided, this step is skipped.

Survivors are then annotated:
- A5: DIAMOND blastp against DIAMOND_DB_ANNOTATION (sprot) — produces A5_annotation.tsv with hit descriptions for each rescued transcript

- A_rescue: Sequences that failed the TPM filter but have protein evidence (DIAMOND hit against DIAMOND_DB_RESCUE, uniprot_trembl) are rescued back into Pool A. This catches real transcripts expressed below the TPM threshold that have clear protein homology.

**Step 2: Pool B (trinity_norm30 rescue)**
Pool B has two distinct phases:

Phase 1 — B0: Base assembly upgrade
  - Before rescuing new transcripts, Pool B first improves the base assembly.
  - trinity30 sequences are compared against bbnorm30 noclass/althi sequences (sequences that EvidentialGene classified as lower quality in bbnorm30)
  - If a trinity30 sequence is longer than its bbnorm30 noclass/althi counterpart above the near-identity threshold (B1B_ID=0.99, B1B_COV=0.95), it replaces the shorter bbnorm30 sequence in the base assembly.

Chimera detection: 
- all B0 replacement candidates are checked for chimeras using DIAMOND dual-hit detection (DIAMOND_DB_CHIMERA, sprot).
- A sequence is flagged as chimeric if it has strong hits to two very different proteins in different regions.
- Flagged sequences are reported in pool_b/chimera_check/b0_chimera_report.txt but are NOT automatically excluded — you should review this report.
- The pipeline continues with non-flagged sequences only.

Phase 2 — B1 onwards: Novel transcript rescue
- Remaining trinity30 sequences (those not used for B0 upgrades) are then screened for transcripts absent from ALL BBNorm okayset sequences:
  - B1a: Absent from bbnorm30 (minimap2)
  - B1b: Absent from bbnorm100 (minimap2)
    - Any bbnorm100 Pool A sequences that have a longer trinity30 counterpart are flagged for removal from Pool A in Step 4.
  - B2:  Minimum CDS length (B_MIN_LEN)
  - B3:  ORF signal filter
  - B4:  TPM filter (Salmon, same logic as Pool A)
  - B5:  DIAMOND annotation (DIAMOND_DB_ANNOTATION)
  - B_rescue: TPM-failed sequences with protein evidence are rescued back

**Step 3: Pool C (trinity_norm100 rescue)**
Pool C rescues transcripts present in trinity_norm100 but absent from all three other normalization conditions:
- C1: Absent from trinity30
- C2: Absent from bbnorm30
- C3: Absent from bbnorm100
- C4: Minimum CDS length (C_MIN_LEN)
- C5: ORF signal filter
- C6: TPM filter
- C7: DIAMOND annotation
- C_rescue: TPM-failed sequences with protein evidence rescued back

Pool C is optional — set EVG_TR100 in your config to enable it. If not set, this step is skipped.

**Step 4: Deduplication**
Merges all three rescue pools and removes any remaining redundancy:
- 4a: Remove Pool A sequences that were superseded by longer Pool B versions
      (identified during B1b). Pool A is updated before merging.
- 4b: Pool B deduplication vs Pool A (minimap2) — removes Pool B sequences
      already represented in Pool A
- 4c: Pool C deduplication vs Pool A + Pool B — removes Pool C sequences
      already represented in either pool

**Step 5: Final assembly**
Combines the base assembly with all rescued and deduplicated transcripts:
  - Base bbnorm30 okayset (with B0 upgrades applied)
  - Pool A rescued transcripts (after B replacement)
  - Pool B rescued transcripts (after dedup vs A)
  - Pool C rescued transcripts (after dedup vs A+B)
  - All sequences renamed with the species prefix (e.g. Ecl_0000001)
  - Complete ID mapping table (old ID -> new ID + source pool)
  - Rescue report with full statistics


### SLURM Resources

Default resource settings are conservative and should work for most datasets.
If a step fails with OUT_OF_MEMORY or TIMEOUT, adjust the relevant settings
in your rescue_config.sh:

  #                    partition       time          memory
  S1_PARTITION="medium"; S1_TIME="48:00:00"; S1_MEM="100G"   # pool_a
  S2_PARTITION="medium"; S2_TIME="48:00:00"; S2_MEM="100G"   # pool_b
  S3_PARTITION="medium"; S3_TIME="48:00:00"; S3_MEM="100G"   # pool_c
  S4_PARTITION="short";  S4_TIME="01:00:00"; S4_MEM="16G"    # dedup
  S5_PARTITION="short";  S5_TIME="00:10:00"; S5_MEM="4G"     # final

Step 0 (precompute) is fast and uses minimal resources.
Steps 1–3 (pool rescues) are the most resource-intensive.
Steps 4–5 (dedup and final) are fast.


### Biology Thresholds

The default thresholds are safe for most mollusc transcriptomes and should
not need adjustment. If you have a specific reason to change them, they are
set in rescue_config.sh:

  A_MIN_LEN=250      Minimum CDS length in bp to consider a transcript
  A_MIN_TPM=0.001    Minimum TPM expression to rescue a transcript
                     (applied per pool — set to 0 to disable TPM filtering)
  MIN_COV=0.80       Minimum alignment coverage for presence/absence test
  MIN_ID=0.85        Minimum alignment identity for presence/absence test
  DIAMOND_EVALUE=1e-5  E-value cutoff for protein evidence

Increasing MIN_LEN or MIN_TPM will produce a smaller, higher-confidence
rescue set. Decreasing them will rescue more transcripts but may include
more noise.

### Full Example
```
# cd into your output dir

#save the config script with all your edits. Make sure you change the prefix!!
nano

# run the script
bash /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/prenorm_rescue/run_rescue_pipeline.sh rescue_config.sh
```

Example config.sh:
```
# rescue_config.sh
# ======================================================================
# Allard Lab - Rare Transcript Rescue Pipeline - Project Configuration
# Copy this template to your working directory, fill paths, and run:
#
#   bash /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/prenorm_rescue/run_rescue_pipeline.sh \
#       rescue_config.sh
# ======================================================================

# ── Output ────────────────────────────────────────────────────────────────────
# Where the rescue pipeline writes all final results
OUTPUT_DIR="/n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed/rrna_assess/rrna_removed/normalized/rescue_assembly"

# ── Scratch ───────────────────────────────────────────────────────────────────
# Where large intermediate files are written (PAF alignments, protein subsets,
# minimap2 working files). Kept for 30 days then auto-deleted.
# Recommended: /n/scratch/users/${USER:0:1}/${USER}
SCRATCH_DIR="/n/scratch/users/${USER:0:1}/${USER}"

# ── Species / sample name ─────────────────────────────────────────────────────
# Short prefix prepended to all final transcript IDs
# e.g. "Bp" -> Bp_0000001, Bp_0000002 ...
ASSEMBLY_PREFIX="Esub"

# ── EvidentialGene okayset directories ───────────────────────────────────────
# Each must contain okayset/combined_assemblies.okay.{mrna,cds,aa}
EVG_BB30="/n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed/rrna_assess/rrna_removed/normalized/bbnorm30/evigene/output_evigene"
EVG_BB100="/n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed/rrna_assess/rrna_removed/normalized/bbnorm100/evigene/output_evigene"
EVG_TR30="/n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed/rrna_assess/rrna_removed/normalized/trinity_norm30/evigene/output_evigene"

# Pool C (trinity100) — optional, comment out if not ready
EVG_TR100="/n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed/rrna_assess/rrna_removed/normalized/trinity_norm100/input_evigene/output_evigene" 

# ── Cleaned reads ─────────────────────────────────────────────────────────────
# Directory containing pre-normalization cleaned reads for Salmon TPM.
# Leave blank to skip TPM quantification.
# Supported naming: *_filtered_R1.fastq.gz, *_R1.fastq.gz, *_val_1.fq.gz etc.
CLEANED_READS_DIR="/n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed/rrna_assess/rrna_removed/"

# ── DIAMOND databases ─────────────────────────────────────────────────────────
# Three databases serve different purposes - each can be set independently.
# Leave any blank to skip that step.
#
# Annotation: used to annotate rescued transcripts (Pool A5/B5/C7)
#   Recommended: sprot.dmnd - manually curated, interpretable hits
DIAMOND_DB_ANNOTATION="/n/data1/hms/cellbio/allard/lab/databases/mollusca_annotation/diamond/sprot.dmnd"

# Rescue: used to rescue TPM-failed sequences that have protein evidence
#   Recommended: uniprot_trembl.dmnd - broadest coverage for molluscs
DIAMOND_DB_RESCUE="/n/data1/hms/cellbio/allard/lab/databases/mollusca_annotation/diamond/uniprot_trembl.dmnd"

# Chimera: used to detect chimeric B0 replacement sequences via dual-hit
#   Recommended: sprot.dmnd now; switch to uniref90_metazoa.dmnd when built
DIAMOND_DB_CHIMERA="/n/data1/hms/cellbio/allard/lab/databases/mollusca_annotation/diamond/sprot.dmnd"

# ── Resume / restart ──────────────────────────────────────────────────────────
# Resume from a specific step after a failure (0 = full run from scratch)
#   0=precompute  1=pool_a  2=pool_b  3=pool_c  4=dedup  5=final
START_FROM=0

# ========================================================================
# SLURM SETTINGS - only adjust if jobs fail with OOM or timeout
# ======================================================================
THREADS=12

#             partition       time          memory
S0_PARTITION="short";  S0_TIME="00:05:00";  S0_MEM="500M"    # precompute (fast)
S1_PARTITION="medium"; S1_TIME="48:00:00";  S1_MEM="100G"    # pool_a
S2_PARTITION="medium"; S2_TIME="48:00:00";  S2_MEM="100G"    # pool_b
S3_PARTITION="medium"; S3_TIME="48:00:00";  S3_MEM="100G"    # pool_c
S4_PARTITION="short";  S4_TIME="01:00:00";  S4_MEM="16G"     # dedup
S5_PARTITION="priority";  S5_TIME="00:10:00";  S5_MEM="4G"    # final (fast)

# ======================================================================
# BIOLOGY THRESHOLDS - safe defaults, only change if you have a reason
# ======================================================================
A_MIN_LEN=250;   B_MIN_LEN=250;   C_MIN_LEN=250     
A_MIN_TPM=0.001; B_MIN_TPM=0.001; C_MIN_TPM=0.001  
B1B_ID="0.99";   B1B_COV="0.95"             
MIN_COV="0.80";  MIN_ID="0.85"              
DIAMOND_EVALUE="1e-5"    
```