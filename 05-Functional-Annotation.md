# Annotating Your Transcriptome on O2
Before you start, you need to have set up your `annot` conda env. Instructions here: [[05a Setup (only once)]]

If you've already set up your `annot` environment, you're all set!

**What the pipeline does:** it runs BUSCO, TransDecoder (only if you have no protein file), DIAMOND against SwissProt/UniProt and NCBI NR, Pfam, SignalP, DeepTMHMM, eggNOG-mapper, TargetP, and InterProScan as separate Slurm jobs. A final step merges everything into one annotation table and checks the results for problems. You launch it once, and it submits and chains all the jobs for you. For what each annotation means, see [[05b Interpreting Functional Annotations]].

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
| `SPECIES` | Short name used as the prefix of every output file (e.g. `Pcarolinus`). |
| `ASSEMBLY_FILE` | Your transcriptome (EvidentialGene `okay.mrna` or Trinity fasta). |
| `PROTEINS_FILE` | Your protein fasta (e.g. EvidentialGene `okay.aa`). If you give one, TransDecoder is skipped. For a Trinity-only assembly, comment this line out and TransDecoder will predict proteins for you. |

**Protein file rules:**
- Sequence lines may contain only letters (and `*`). A `.` or any other symbol makes DIAMOND stop with `Invalid character in sequence`. See Troubleshooting.
- **Do not edit or replace the protein file while any job from the run is queued or running.** Some steps read it for hours, and the NR search works from chunks cut from it at the start. If you must fix it: cancel the run (jobs and their `annot_check_*` watchers), fix the file, delete the `diamond_nr` folder in your scratch run directory, and start again.

**Choose your analyses (set `true` or `false`):**
- **BUSCO lineages** (`RUN_BUSCO_*`): `EUKARYOTA`, `METAZOA` and `MOLLUSCA` are on by default. Turn on `CHLOROPHYTA` / `VIRIDIPLANTAE` only if your sample contains algal or plant sequences (e.g. kleptoplasty). `ALVEOLATA` is for dinoflagellate symbionts and will score low. Each lineage is its own job. `BUSCO_MODE` is `transcriptome` for an mRNA assembly and `proteins` for a protein file.
- **`SIGNALP_ORGANISM`**: `eukarya` for eukaryotes, `other` for bacteria or archaea.
- **eggNOG scope** (`RUN_EGGNOG_*`): `UNRESTRICTED` (the default) searches the whole eggNOG database and is the right choice for most projects. The clade-restricted options (Metazoa, Eukaryota, Bacteria, ...) each run as an extra pass with their own output file. **Check which ones are `true` before you submit**, because it is easy to leave a clade-restricted one on by mistake.
- **TargetP**: `RUN_TARGETP`, plus `TARGETP_RUN_NONPLANT` and `TARGETP_RUN_PLANT` to choose the model(s). Use the plant model for anything with plastids or plant/algal sequences.
- **InterProScan** (`RUN_INTERPROSCAN`): the slowest step. Turn it off if you only need a quick first look.
- Setting `RUN_TARGETP` or `RUN_INTERPROSCAN` to `false` is the lasting way to leave a step out of every run.

**Memory overrides (end of the file):** leave every one blank. Blank means each step uses its own default, which we set from measured runs. Only set one if that specific step fails with an out-of-memory error. The failure email names the step, and you then set just that line.

## 2. Check, then run the annotation
Always do a dry run first. It submits nothing and prints which steps would run, in what order and with what time limits:
```bash
cd /path/to/your/project
bash /n/data1/hms/cellbio/allard/lab/pipelines/annotation/run_annotation.sh annot_config.sh --dry-run
```
When the plan looks right, run it for real:
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/annotation/run_annotation.sh annot_config.sh
```
Read the plan, then type `y` at the `Submit jobs? (y/n)` prompt.

**Check the `Email:` line in the plan.** If it says `none (no ~/.forward)`, you will get **no** emails. Create the file first (`echo you@hms.harvard.edu > ~/.forward`) and start again.

You can log out after it prints the job list. Everything is submitted up front with dependencies.

## 3. While it runs
```bash
squeue -u $USER -o "%.12i %.22j %.8T %.10M %.20R"
```
- Each step appears as its own job (`busco_*`, `diamond_uniprot`, `nr_worker`, `pfam_scan`, `eggnog`, ...). The NR search, SignalP, DeepTMHMM and TargetP run as arrays of chunks.
- Jobs named **`annot_check_*` are watchers**. They are not failures. They sit pending and only wake up if the step they watch fails. **Do not cancel them by accident.** If you cancel a step on purpose, cancel its watcher and the jobs that depend on it too, or you will get a failure email.
- Logs are in `OUTPUT_DIR/logs/` (`.out` and `.err` per job) and results in `OUTPUT_DIR/results/<step>/`.

**Rough run times** (examples from our own runs; they depend heavily on size):

| Step | Example |
|---|---|
| DIAMOND SwissProt/UniProt | 6-8 h, mostly the UniProt tier. It does not grow much with protein count. |
| NR DIAMOND | the longest step: 5-9 h per chunk of about 2,000 proteins. A 150k-protein proteome has about 80 chunks, so it takes **days**. |
| Pfam | about 4 h for 27k proteins, about 23 h for 155k. A ~500k proteome needs days (limit 96 h). |
| eggNOG | about 6 h for 27k proteins, about 18 h for 155k |
| InterProScan | about 4 h for 27k proteins, about 16 h for 155k |
| SignalP | about 15 min per chunk |
| DeepTMHMM | 6-10 h per chunk |
| TargetP | about 6 h per chunk |

Large steps wait in the queue as well, so the whole run commonly takes several days.

## 4. Emails: what to expect
You are emailed **only when something needs attention or when the run is finished**. Silence while jobs run is normal.

- **Where emails go.** They are sent to the address in your `~/.forward` file, so there is nothing to set in the config.
- **Step failure email.** If a step fails, you get one email naming the step. It lists the exact log files for the failed job(s) and the exact command to resume. Read the `.err` file it names first.
- **No flood of emails.** If step A fails, the steps after it that depended on A never start. They do **not** send their own failure emails. Anything suppressed this way is listed in `OUTPUT_DIR/logs/cascade_suppressed.log`.
- **NR search retries on its own.** If NR chunks fail, the merge job resubmits them automatically (up to 5 attempts, splitting a chunk in half from the second attempt). You only get an email if it runs out of attempts.
- **Final email.** The last step (`combine_annotations`) sends one email when it finishes.
  - A normal subject means every enabled step was complete and passed the integrity checks (section 6).
  - A **PARTIAL** tag means the table was written but something is missing, incomplete or failed a check. The email and `OUTPUT_DIR/results/combined_annotation/combine_status.log` list exactly what.
- **Quiet interim runs.** If combine starts while a slow step is still running, it writes a provisional table, re-queues itself, and sends **no** email and no completion marker. You will only hear from the final run.

## 5. Restarting and re-running parts
The launcher is safe to run again at any time. It reads the run's saved state and the scheduler, then:
- leaves **finished** steps alone,
- leaves steps that are **currently running or pending** alone,
- submits only what is missing or failed.

So after fixing a problem you just run the same command again. You choose what to run with these options:

| You want to... | Command (add after the config file) |
|---|---|
| Resume after a failure | the exact command in the failure email (e.g. `--steps eggnog`) |
| Run only some steps | `--steps pfam,eggnog` |
| Start at one step and run everything after it | `--from transdecoder` |
| Re-run a step that is already complete | `--steps eggnog --force` |
| Skip a step for one run | `--skip tmhmm` or `--skip signalp,tmhmm` (names or step numbers, comma-separated). The step is not submitted and the final table is built without waiting for it. **This applies only to the run you give it on.** Each launcher run replaces the skip list, so repeat it on later runs, or turn the step off in the config. |
| See what would happen without submitting | `--dry-run` |
| See all options | `--help` |

Step names: `busco`, `transdecoder`, `diamond_uniprot`, `diamond_nr`, `pfam`, `signalp`, `tmhmm`, `eggnog`, `targetp`, `interproscan`, `combine_annotations`.

**Rules to know:**
- `--force` re-runs a *finished* step. It will not override a step that is still running. `scancel` the job and its watcher first if you really want to restart it.
- **You don't need to list `combine_annotations`.** Whenever you run steps with `--steps`, the final table is rebuilt automatically after them. If other steps are still running, combine waits for them, and only the final run sends the completion email. To leave it out for one run, add `--skip combine_annotations`.
- **Jobs run the script version they were submitted with.** If the pipeline is updated while your jobs are queued, those jobs keep the old version. Re-run a step to pick up changes.
- **If you change an input file** (new protein fasta, fixed sequences), the intermediate files from the earlier run in your scratch folder are stale. The NR search chunks are cut from the protein file once and reused, and any existing chunk results are accepted as finished. After changing the protein file, delete the **whole** `diamond_nr` folder in your scratch run directory, not just the chunk files, then re-run with `--steps diamond_nr --force`.
- **Intermediate files in scratch are deleted after 30 days.** Results in `OUTPUT_DIR` are kept. If you come back to an old run and re-run a step, any scratch files it needs are rebuilt, which can take as long as the original run.

## 6. Checking your results
A step that finishes without an error is not necessarily complete. Several problems we found completed with no error at all. Run the integrity check on any finished run:
```bash
bash /n/data1/hms/cellbio/allard/lab/pipelines/annotation/utils/check_run_integrity.sh /path/to/OUTPUT_DIR
```
It reads files only and takes a minute or two. It checks that:
- the protein file has no characters DIAMOND rejects;
- SignalP and Pfam covered every protein;
- the SwissProt output holds as many proteins as DIAMOND reported;
- NR and eggNOG are not missing hits for proteins that have a SwissProt hit, overall or in any stretch of the file.

Each line is `[ OK ]`, `[WARN]` or `[FAIL]`. A `[FAIL]` means that step's output is incomplete, so re-run it with `--steps <step> --force`. A `[WARN]` means worth a look but not necessarily wrong.

It does **not** check TMHMM, TargetP, InterProScan or BUSCO coverage. The NR and eggNOG checks compare against SwissProt hits, so a stretch of the file with no SwissProt hits cannot be judged.

Combine runs the same checks on its final run and writes the result into `combine_status.log`. A `[FAIL]` there tags the email PARTIAL. A `[WARN]` does not.

## Troubleshooting
- **`Invalid character in sequence: '.'` in a DIAMOND log:** your protein FASTA contains `.` characters. Replace them with `X` in the sequence lines only, then follow the "If you change an input file" rule above (chunk files made from the earlier version of the fasta must be rebuilt):
  ```bash
  sed '/^>/! s/\./X/g' proteins.aa > proteins_clean.aa
  ```
- **DIAMOND version error, or very few hits:** run `bash /n/data1/hms/cellbio/allard/lab/utils/check_annot_env.sh` inside `annot`. DIAMOND must be 2.2.8 or newer. Older versions silently lose part of their output, and the DIAMOND steps refuse to run on them.
- **A step shows complete but its output is empty or tiny:** treat it as failed. Run the integrity check (section 6), then re-run it with `--steps <step> --force`, and tell Elissa if it keeps happening.
- **Out of memory (`oom-kill` in the `.err`, or exit code 137):** set only that step's memory line in your config and re-run the same command.
- **No emails arrived:** check the `Email:` line in the plan (section 2) and that `~/.forward` exists.