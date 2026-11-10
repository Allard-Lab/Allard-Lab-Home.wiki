# Annotating Your Transcriptome on O2
Before you start, you need to have set up your `annot` conda env. Instructions here: [[05a Setup (only once)]]

If you've already set up your `annot` environment, you're all set!

**What the pipeline does:** it runs BUSCO, TransDecoder (only if you have no protein file), DIAMOND against SwissProt/UniProt and NCBI NR, Pfam, SignalP, DeepTMHMM, eggNOG-mapper, TargetP, and InterProScan as separate Slurm jobs. A final step merges everything into one annotation table. You launch it once, and it submits and chains all the jobs for you.

## 1. Config file
Copy the template and edit it for your project:
```bash
cp /n/data1/hms/cellbio/allard/lab/pipelines/annotation/annot_config_TEMPLATE.sh annot_config.sh
nano annot_config.sh
```
The template is commented throughout and holds all the settings for your run. These are the ones you must set:

| Setting | What to put |
|---|---|
| `OUTPUT_DIR` | Where your results, logs and run state go. Use a folder on `/n/data1`, **not** on scratch. |
| `SCRATCH_DIR` | Leave it at the default (your own scratch folder). Large intermediate files go here and **are deleted automatically after 30 days**. |
| `SPECIES` | Short name used as the prefix of every output file (e.g. `Eclarki`). |
| `ASSEMBLY_FILE` | Your transcriptome (EvidentialGene `okay.mrna` or Trinity fasta). |
| `PROTEINS_FILE` | Your protein fasta (e.g. EvidentialGene `okay.aa`). If you give one, TransDecoder is skipped. For a Trinity-only assembly, comment this line out and TransDecoder will predict proteins for you. |

**Protein file rules:** sequence lines may contain only letters. A `.` or other symbol makes DIAMOND stop with `Invalid character in sequence`. See Troubleshooting.

**Choose your analyses (set `true` or `false`):**
- **BUSCO lineages** (`RUN_BUSCO_*`): `EUKARYOTA`, `METAZOA` and `MOLLUSCA` are on by default. Turn on `CHLOROPHYTA` / `VIRIDIPLANTAE` only if your sample contains algal or plant sequences (e.g. kleptoplasty). `ALVEOLATA` is for dinoflagellate symbionts and will score low. Each lineage is its own job. `BUSCO_MODE` is `transcriptome` for an mRNA assembly and `proteins` for a protein file.
- **`SIGNALP_ORGANISM`**: `eukarya` for eukaryotes, `other` for bacteria or archaea.
- **eggNOG scope** (`RUN_EGGNOG_*`): `UNRESTRICTED` (the default) searches the whole eggNOG database and is the right choice for most projects. The clade-restricted options (Metazoa, Eukaryota, Bacteria, ...) each run as an extra pass with their own output file.
- **TargetP**: `RUN_TARGETP`, plus `TARGETP_RUN_NONPLANT` and `TARGETP_RUN_PLANT` to choose the model(s). Use the plant model for anything with plastids or plant/algal sequences.
- **InterProScan** (`RUN_INTERPROSCAN`): the slowest step. Turn it off if you only need a quick first look.

**Memory overrides (end of the file):** leave every one blank on your first run. Only set one if that specific step fails with an out-of-memory error. The failure email names the step, and you then set just that line.

## 2. Check, then run the annotation
Always do a dry run first. It submits nothing and prints which steps would run, in what order and with what time limits:
```bash
cd <your project directory>
bash /n/data1/hms/cellbio/allard/lab/pipelines/annotation/run_annotation.sh annot_config.sh --dry-run
```
When the plan looks right, run it for real:
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/annotation/run_annotation.sh annot_config.sh
```
Full example:
```bash
cd /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/rescue_assembly/final_assembly/annotation
bash /n/data1/hms/cellbio/allard/lab/pipelines/annotation/run_annotation.sh annot_config.sh
```
You can log out after it prints the job list. Everything is submitted up front with dependencies.

## 3. While it runs
```bash
squeue -u $USER -o "%.12i %.22j %.8T %.10M %.20R"
```
- Each step appears as its own job (`busco_*`, `diamond_uniprot`, `nr_worker`, `pfam`, `eggnog`, ...). The NR search, SignalP, DeepTMHMM and TargetP run as arrays of chunks.
- Jobs named **`annot_check_*` are watchers**. They are not failures. They sit pending and only wake up if the step they watch fails. **Do not cancel them.**
- Logs are in `OUTPUT_DIR/logs/` (`.out` and `.err` per job) and results in `OUTPUT_DIR/results/<step>/`.

**Rough run times** (they depend heavily on size; these are examples from our own runs):

| Step | Example |
|---|---|
| Pfam | about 9 h for 63k proteins; a 486k-protein proteome needs days (limit is 96 h) |
| eggNOG | about 6 h for 27k proteins |
| InterProScan | about 4 h for 27k proteins |
| NR DIAMOND | the longest step: 2-9 h per chunk, many chunks, so **days** for a large proteome |

Large steps wait in the queue as well, so the whole run commonly takes several days.

## 4. Emails: what to expect
You are emailed **only when something needs attention or when the run is finished**. Silence while jobs run is normal.

- **Step failure email.** If a step fails, you get one email naming the step. It lists the exact log files for the failed job(s) and the exact command to resume. Read the `.err` file it names first.
- **No flood of emails.** If step A fails, the steps after it that depended on A never start. They do **not** send their own failure emails. Anything suppressed this way is listed in `OUTPUT_DIR/logs/cascade_suppressed.log`.
- **NR search retries on its own.** If NR chunks fail, the merge job resubmits them automatically (up to 5 attempts, splitting a chunk in half from the second attempt). You only get an email if it runs out of attempts.
- **Final email.** The last step (`combine_annotations`) sends one email when it finishes.
  - A normal subject means every enabled step was complete and merged.
  - A **PARTIAL** tag means the table was written but something is missing or incomplete (for example some NR chunks). The email and `OUTPUT_DIR/results/combined_annotation/combine_status.log` list exactly what.
- **Quiet interim runs.** If combine starts while a slow step is still running, it writes a provisional table, re-queues itself, and sends **no** email and no completion marker. You will only hear from the final run.

## 5. Restarting and re-running parts
The launcher is safe to run again at any time. It reads the run's saved state and the scheduler, then:
- leaves **finished** steps alone,
- leaves steps that are **currently running or pending** alone,
- submits only what is missing or failed.
- After re-running a step, check that the final table was rebuilt. The pipeline normally re-runs `combine_annotations` for you; if it isn't in the job list, add it: `--steps eggnog,combine_annotations`.

So after fixing a problem you just run the same command again. You choose what to run with these options:

| You want to... | Command (add after the config file) |
|---|---|
| Resume after a failure | the exact command in the failure email (e.g. `--steps eggnog,combine_annotations`) |
| Run only some steps | `--steps pfam,eggnog` |
| Start at one step and run everything after it | `--from transdecoder` |
| Re-run a step that is already complete | `--steps eggnog --force` |
| Give up on a step for good | `--skip tmhmm` or `--skip signalp,tmhmm` (names or step numbers, comma-separated). The step is remembered as skipped, so it is never submitted or waited for, and the final table is built without it |
| See what would happen without submitting | `--dry-run` |
| See all options | `--help` |

Step names: `busco`, `transdecoder`, `diamond_uniprot`, `diamond_nr`, `pfam`, `signalp`, `tmhmm`, `eggnog`, `targetp`, `interproscan`, `combine_annotations`.

**Rules to know:**
- `--force` re-runs a *finished* step. It will not override a step that is still running. `scancel` the job first if you really want to restart it.
- You don't need to list `combine_annotations`. Whenever a step is (re)run, the final table is rebuilt automatically after it finishes.
- **If you change an input file** (new protein fasta, fixed sequences), the intermediate files from the earlier run in your scratch folder are stale. In particular, the NR search chunks are cut from the protein file once and reused. After changing the protein file, delete the entire `diamond_nr` folder in your scratch run directory before re-running the DIAMOND steps with `--force`.
- **Intermediate files in scratch are deleted after 30 days.** Results in `OUTPUT_DIR` are kept. If you come back to an old run and re-run a step, any scratch files it needs are rebuilt, which can take as long as the original run.

## Troubleshooting
- **`Invalid character in sequence: '.'` in a DIAMOND log:** your protein FASTA contains `.` characters. Replace them with `X` in the sequence lines only, then re-run from the DIAMOND steps. Chunk files made from the earlier version of the fasta must be rebuilt too (see the note above on changed inputs):
  ```bash
  sed '/^>/! s/\./X/g' proteins.aa > proteins_clean.aa
  ```
- **DIAMOND errors about the version, or very few hits:** run `bash /n/data1/hms/cellbio/allard/lab/utils/check_annot_env.sh` inside `annot`. DIAMOND must be 2.2.8 or newer.
- **A step shows complete but its output is empty or tiny:** treat it as failed. Re-run it with `--steps <step> --force`, and tell Elissa if it keeps happening.
- **Out of memory (`oom-kill` in the `.err`, or exit code 137):** set only that step's memory line in your config and re-run the same command.