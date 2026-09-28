# Running EvidentialGene
> [←](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/Transcriptome%20Assembly%20Workflow.md) If you are not finished with **optional** rRNA removal, cleaning, or pre-normalization steps [go back to the Workflow Overview](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/Transcriptome%20Assembly%20Workflow.md).
> 
> → If you have already ran EvidentialGene, then you are done! 

## Running Assemblers
The `launch_parallel_assemblies.sh` script submits separate SLURM jobs for each assembler × sample group. 

By default, this script runs `Trinity`, `RNABloom`, and `rnaSPAdes`. Using TransAbyss is implemented, but has not worked well in my experience. 

The script will attempt to calculate the ideal amount of time, memory, and CPUs to request since each assembler has vastly different requirements. It's usually pretty good, but sometimes the calculations are off and a job will fail. However, you will be able to restart any failed jobs easily 

This script will check all your output directories for existing assemblies and skip any that are already complete. This allows you to restart by running the same command if some of your assemblies fail for some reason, or you need to adjust resources for them. 

```less
Usage: bash launch_parallel_assemblies.sh -i trimmed_dir -o output_dir -w scratch_dir [options]

Options:
  -i  Directory containing trimmed FASTQ files             (required)
  -o  Output directory for assemblies                      (required)
  -w  Scratch directory for intermediate files             (required)
        Recommended: /n/scratch/users/${USER:0:1}/${USER}
        Intermediate assembler working dirs written here.
        Final FASTA files copied to output_dir/evigene_input/
        Scratch preserved, auto-deleted after 30 days.

  --no-normalize          Pass --no_normalize_reads to Trinity.
                          Use when input reads are pre-normalized
                          (e.g. via BBNorm or Trinity normalization scripts).
                          Has no effect on rnaSPAdes, rnabloom, or Trans-ABySS.

  --assemblers <list>     Comma-separated list of assemblers to run.
                          Default: trinity,rnaspades,rnabloom
                          Valid:   trinity, rnaspades, rnabloom, transabyss

  --yes, -y               Skip the interactive confirmation prompt.
                          For power users only — double-check resource estimates
                          before using this flag.

RESOURCE ESTIMATION
-------------------
Compressed input file sizes are measured per sample group. Memory and CPUs
are calculated with:

  mem_GB = ceil(total_compressed_GB × SCALE × BUFFER) + BASE_GB
           rounded up to nearest MEM_ROUND_GB

The 1.6× BUFFER means: if the estimate is accurate the job uses ~63% of
requested memory, satisfying a ≥50% utilization target with OOM headroom.

Tune MEM_SCALE_* and MEM_RESOURCE_BUFFER if jobs repeatedly OOM or waste.

JOB ID TRACKING
---------------
Every submitted job ID is recorded in <outdir>/submitted_job_ids.txt.
On re-run, each assembler block checks whether its prior job is still
PENDING or RUNNING in SLURM (by ID, not by name) before attempting a new
submission, preventing duplicate jobs regardless of job-name collisions.
```

If you ran pre-normalization then you need to include the `--no-normalize` flag, which skips Trinity's default normalization. In this example, the input was not pre-normalized, so we omit that flag:

### Example
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/evigene/launch_parallel_assemblies.sh \
-i /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed \
-o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/evigene \
-w /n/scratch/users/${USER:0:1}/${USER}
```

### Restarting a Failed Job
Because these scripts try not to over-request resources, sometimes they will fail due to time-limits, out-of-memory, etc. If this happens, the script should easily handle re-running the failed assemblies with custom memory and time allocations, while also skipping any assemblies that already finished successfully. For example, say I ran `launch_parallel_assemblies.sh` on a set of data and rnaspades and rnabloom finish successfully, but trinity ran out of memory. 

You **should not need to wait** for the other assemblers to finish, the script should recognize that they are running and skip them. Make sure you check before confirming with 'y' so that you don't schedule duplicate jobs

```bash
bash launch_parallel_assemblies.sh --no-normalize \
-i /n/data1/hms/cellbio/allard/lab/elissa/sea_robins/sea_robin_txm/trimmed/normalized/trinity_norm30 \
-o /n/data1/hms/cellbio/allard/lab/elissa/sea_robins/sea_robin_txm/trimmed/normalized/trinity_norm30/evigene \
-w /n/scratch/users/${USER:0:1}/${USER} \
--mem-override trinity=128
```

## Running EvidentialGene
This script quite simply runs EvidentialGene. The script will combine all the outputs from your assembler, deduplicate them, then runs EvidentialGene. When EvidentialGene is done, the script automatically splits the "main" and "alternative" classification transcripts into two separate files. The main are the "best" representatives identified by EvidentialGene and the alternatives are alternative versions of those transcripts, such as allelic variations. You will always have access to those alternatives, but they are omitted from the final assembly because EvidentialGene is doing its job of culling duplicates for us. 

### Usage
```
Usage: sbatch run_evigene.slurm -i input_dir -o output_dir -s species_name \
                                 -w work_dir [--cdhit]

Options:
  -i  Directory containing assembler output FASTA files     (required)
  -o  Output directory for final results                     (required)
  -s  Species name for EvidentialGene (e.g. Elysia_clarki)  (required)
  -w  Scratch/working directory for intermediate files       (required)
        Recommended: /n/scratch/users/${USER:0:1}/${USER}
        Large intermediate files (combined FASTAs, dedup intermediates)
        are written here and kept for 30 days then auto-deleted.
        Final okayset/ and combined_assemblies.fasta copied to -o.
  --cdhit  Enable CD-HIT-EST pre-clustering before EvidentialGene.
```

### Example
```
sbatch /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/evigene/run_evigene.slurm \
-i /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/evigene/evigene_input \
-o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/evigene/output_evigene \
-s Elysia_clarki \
-w /n/scratch/users/${USER:0:1}/${USER}
```