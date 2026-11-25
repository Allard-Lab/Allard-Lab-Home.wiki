# Running EvidentialGene
> [[←|Workflow Overview]] If you are not finished with **optional** rRNA removal, cleaning, or pre-normalization steps [[go back to the Workflow Overview| Workflow Overview]].
> 
> → If you have already ran EvidentialGene, then you are done! You can move on to [[05 Functional Annotation]].

> **First time?** Set up the `evigene` conda environment before running anything: [[04a EvidentialGene Setup]].

## Running Assemblers
The `launch_parallel_assemblies.sh` script submits separate SLURM jobs for each assembler × sample group. 

By default, this script runs `Trinity`, `RNABloom`, and `rnaSPAdes`. Using TransAbyss is implemented, but has not worked well in my experience. 

The script will attempt to calculate the ideal amount of time, memory, and CPUs to request since each assembler has vastly different requirements. It's usually pretty good, but sometimes the calculations are off and a job will fail. However, you will be able to restart any failed jobs easily. 

This script will check all your output directories for existing assemblies and skip any that are already complete. This allows you to restart by running the same command if some of your assemblies fail for some reason, or you need to adjust resources for them. 

### SLURM account
All jobs are submitted under the `allard_coa431` account by default. To use a different account, add `--account=<name>` (or `--account <name>`). The account is applied to **every** job the script submits (all assemblers, the summary job, and the failure-check job).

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

  --account <name>        SLURM account for all submitted jobs.
                          Also accepts --account=<name>.
                          Default: allard_coa431

  --no-normalize          Pass --no_normalize_reads to Trinity.
                          Use when input reads are pre-normalized
                          (e.g. via BBNorm or Trinity normalization scripts).
                          Has no effect on rnaSPAdes, rnabloom, or Trans-ABySS.

  --assemblers <list>     Comma-separated list of assemblers to run.
                          Default: trinity,rnaspades,rnabloom
                          Valid:   trinity, rnaspades, rnabloom, transabyss

  --mem-override <KEY=GB>       Override memory, in GB (a plain number, e.g. 128;
                                a trailing "G" is tolerated). KEY is either an
                                assembler name (applies to all sample groups)
                                or assembler:group (one group only).
                                Repeatable.
                                  --mem-override trinity=128
                                  --mem-override trinity:fin-ganglia=128
  --time-override <KEY=TIME>    Override walltime (SLURM format, e.g.
                                6-00:00:00). Same KEY syntax. Repeatable.
  --partition-override <KEY=P>  Override partition. Same KEY syntax.
                                Repeatable.
  --cpu-override <KEY=N>        Override CPU count. Same KEY syntax.
                                Repeatable.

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
Requests are capped at 250 GB RAM and 20 CPUs (overrides are not capped).

Default partitions and time limits:
  Trinity       medium  4 days
  rnaSPAdes     short   12 hours
  rnabloom      short   12 hours
  Trans-ABySS   long    7 days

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

To charge the jobs to a different account, add the flag:
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/evigene/launch_parallel_assemblies.sh \
-i /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed \
-o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/evigene \
-w /n/scratch/users/${USER:0:1}/${USER} \
--account=other_account
```

### Reading the resource table
Before anything is submitted, the script prints a table for every sample group and asks you to confirm:

```less
  Group: fin-ganglia       12.40 GB compressed input
    v rnaspades     already complete (skip)
    ~ rnabloom      already in queue - job 1234567 (skip)
    x trinity       ->  128G RAM, 16 CPUs, medium, 4-00:00:00 [override: mem]
```

| Symbol | Meaning |
|---|---|
| `v` | Assembly already finished. Nothing will be submitted. |
| `~` | A job for this assembler and group is already pending or running. Nothing will be submitted. |
| `x` | A new job **will** be submitted with the memory, CPUs, partition, and walltime shown. |

`[override: ...]` lists which of `mem`, `cpu`, `time`, and `partition` came from your override flags rather than the automatic estimate.

### Restarting a Failed Job
Because these scripts try not to over-request resources, sometimes they will fail due to time-limits, out-of-memory, etc. If this happens, the script should easily handle re-running the failed assemblies with custom memory and time allocations, while also skipping any assemblies that already finished successfully. For example, say I ran `launch_parallel_assemblies.sh` on a set of data and rnaspades and rnabloom finish successfully, but trinity ran out of memory. 

You **should not need to wait** for the other assemblers to finish, the script should recognize that they are running and skip them. Make sure you check the table before confirming with 'y' so that you don't schedule duplicate jobs (see [Reading the resource table](#reading-the-resource-table)).

Re-run the **same command** you used originally, plus an override. For example, to give Trinity more memory:

```bash
bash launch_parallel_assemblies.sh --no-normalize \
-i /n/data1/hms/cellbio/allard/lab/elissa/sea_robins/sea_robin_txm/trimmed/normalized/trinity_norm30 \
-o /n/data1/hms/cellbio/allard/lab/elissa/sea_robins/sea_robin_txm/trimmed/normalized/trinity_norm30/evigene \
-w /n/scratch/users/${USER:0:1}/${USER} \
--mem-override trinity=128
```

Other common fixes (all repeatable, and can be combined):

```bash
# Only one sample group ran out of memory:
--mem-override trinity:fin-ganglia=128

# Job hit the time limit:
--time-override trinity=6-00:00:00

# Job needs a longer partition than the default:
--time-override rnaspades=2-00:00:00 --partition-override rnaspades=medium
```

A few things to know about overrides:

- Memory is a plain number of GB (`128`, not `128GB`).
- Overrides apply **only to the command you typed them on**. They are not remembered, so include them again if you re-run the command.
- Group names must match the detected sample groups exactly. A misspelled assembler or group name stops the script with an error that lists the valid groups, rather than being silently ignored.
- Overrides are not limited by the 250 GB / 20 CPU cap on automatic estimates. Request only what the partition can actually provide.

> **Keep the same `-o` path as the original run.** Scratch directories and checkpoints are keyed to the exact output path, so changing it (even by adding or removing a trailing or leading slash) starts the assembly over from scratch.

### Checking on your jobs and finding logs
Monitor with `squeue -u $USER`. All logs are in `<output_dir>/logs/`:

| File | Contents |
|---|---|
| `launch_<timestamp>.log` | The launcher's own output (what was submitted and with what resources) |
| `trinity_<group>_<jobid>.log` | Trinity |
| `spades_<group>_<jobid>.log` | rnaSPAdes |
| `bloom_<group>_<jobid>.log` | RNA-Bloom |
| `<jobname>_<jobid>.slurm.out` | SLURM-level output. Check here if a job died before its own log started (startup errors, out-of-memory kills) |
| `pipeline_failed_<jobid>.log` | Output of the failure-notification job |

If any assembly job fails, you'll get an email (requires an address in `~/.forward`) with the log location and a `sacct` command to see which job failed. A summary job runs once all assembly jobs have ended, whether or not they succeeded.

> **A pending job called `assembly_check` is normal.** It only runs if an assembly fails. If everything succeeds, it may sit in `squeue` as pending with reason `DependencyNeverSatisfied`. This is harmless, and you can remove it with `scancel <jobid>`.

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

The script is submitted under the `allard_coa431` account by default (set in its `#SBATCH --account` header). To use a different account, pass `--account` to `sbatch` **before** the script name. Anything after the script name is treated as an argument to the script itself:

```
sbatch --account=other_account run_evigene.slurm -i ... -o ... -s ... -w ...
```

The same applies to resources: for example, `sbatch --mem=250G run_evigene.slurm ...` overrides the default 32 GB.

### Example
```
sbatch /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/evigene/run_evigene.slurm \
-i /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/evigene/evigene_input \
-o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/evigene/output_evigene \
-s Elysia_clarki \
-w /n/scratch/users/${USER:0:1}/${USER}
```

### Logs
The main log is written inside the output directory. SLURM also writes a small `slurm_evigene_<jobid>.out` file **in the directory you submitted from**. It is usually empty because the script redirects to its own log, but it captures anything that goes wrong before that point, such as a missing or mistyped option. If a job fails immediately and there is no main log, check there first. Submit from a directory you can write to, or the job will fail without any message. Empty `slurm_*.out` files are safe to delete:

```bash
find . -maxdepth 1 -name 'slurm_*.out' -size 0 -delete
```

### Troubleshooting
If a job dies immediately with `command not found` (for example `Trinity`, `rnabloom`, or `cd-hit-est`), the environment is missing or broken. See [[Setting up the EvidentialGene Environment]] and run the environment check.