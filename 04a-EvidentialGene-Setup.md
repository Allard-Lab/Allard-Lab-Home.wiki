# Setting up the EvidentialGene Environment
> [[←|Running EvidentialGene]] Back to running the assemblers and EvidentialGene.

The assembly scripts (`launch_parallel_assemblies.sh`, `run_evigene.slurm`) rely on a conda environment named **`evigene`**. You only need to build it **once**.

The environment provides:

| Purpose | Tools |
|---|---|
| Assemblers | Trinity, rnaSPAdes (SPAdes), RNA-Bloom, Trans-ABySS (optional) |
| EvidentialGene support | CD-HIT, BLAST+, exonerate (`fastanrdb`), Perl |
| General | samtools, Java |

> EvidentialGene's own Perl scripts (e.g. `tr2aacds.pl`) are not conda packages. They come from the pipeline directory, not from this environment.

## 1. Create the `evigene` conda environment

Build it on a compute node (solving on a login node is slow and can get killed):
```bash
srun -p interactive -c 4 --mem=16G -t 2:00:00 --pty bash
conda activate            # reset to base
conda env create -f /n/data1/hms/cellbio/allard/lab/utils/evigene_env.yml
conda activate evigene
bash /n/data1/hms/cellbio/allard/lab/utils/check_evigene_env.sh
```

This takes a while because Trinity and SPAdes pull in many dependencies. Let it finish.

If the check prints `All required tools found`, you are done. You do not need to repeat this unless the environment breaks.

## 2. Check the environment

Any time you suspect a problem (for example `command not found` in a job log), run:

```bash
conda activate evigene
bash /n/data1/hms/cellbio/allard/lab/utils/check_evigene_env.sh
```

Example output:

```less
Checking evigene environment (/home/abc123/miniconda3/envs/evigene)
  OK       Trinity
  OK       rnaspades.py
  OK       rnabloom
  MISSING  cd-hit-est
  ...
1 required tool(s) missing.
```

## 3. Troubleshooting

| Symptom | Fix |
|---|---|
| `EnvironmentNameNotFound` / `Could not find conda environment: evigene` | The environment hasn't been built under your account. Do step 1. |
| Solve takes forever or the process is killed | You are on a login node. Use the `srun` line above. |
| `CondaValueError: prefix already exists` | You already have an `evigene` environment. To rebuild it: `conda env remove -n evigene`, then repeat step 1. |
| Check script reports `MISSING` | Rebuild from the `.yml` (above), or `conda install -n evigene -c conda-forge -c bioconda <package>`. |
| Jobs fail with `command not found` but the check passes | The job isn't activating the environment. Check the log header for conda messages, and look in `<output_dir>/logs/*.slurm.out`. |

---

## For maintainers: creating / updating the `.yml`

The `.yml` should be exported from a **known-working** environment, not written by hand.

### Export from a working environment
```bash
conda activate evigene
conda env export -n evigene --no-builds | grep -v '^prefix:' \
    > /n/data1/hms/cellbio/allard/lab/utils/evigene_env.yml
```

- `--no-builds` drops platform-specific build strings, so the file is more portable between nodes.
- Removing the `prefix:` line is needed because it contains your personal conda path.
- `--from-history` is an alternative that lists only the packages you explicitly installed. The file is cleaner, but versions of everything else are re-solved, so rebuilds may differ over time. For a pipeline you want to reproduce, the full export above is the better choice.

### Test the exported file before publishing
Build it under a different name to confirm it works from scratch:

```bash
srun -p interactive -c 4 --mem=16G -t 2:00:00 --pty bash
conda env create -n evigene_test -f /n/data1/hms/cellbio/allard/lab/utils/evigene_env.yml
conda activate evigene_test
bash /n/data1/hms/cellbio/allard/lab/utils/check_evigene_env.sh
conda deactivate && conda env remove -n evigene_test
```

### Starting point if you don't have an export
This is a minimal template. Trinity, SPAdes, and Trans-ABySS can conflict when solved together, which is another reason to prefer an export from an env that already works.

```yaml
name: evigene
channels:
  - conda-forge
  - bioconda
dependencies:
  - trinity
  - spades
  - rnabloom
  - transabyss
  - cd-hit
  - blast
  - exonerate
  - samtools
  - perl
  - openjdk
```

### `check_evigene_env.sh`
Save as `/n/data1/hms/cellbio/allard/lab/utils/check_evigene_env.sh`:

```bash
#!/bin/bash
# Verify the active conda env provides every tool the assembly pipeline needs.
# Usage: conda activate evigene && bash check_evigene_env.sh

REQUIRED=(Trinity rnaspades.py rnabloom cd-hit-est blastn makeblastdb
          fastanrdb samtools java perl jellyfish salmon)
OPTIONAL=(transabyss)

if [[ "${CONDA_DEFAULT_ENV:-}" != "evigene" ]]; then
    echo "WARNING: active env is '${CONDA_DEFAULT_ENV:-none}', not 'evigene'."
    echo "         Run: conda activate evigene"
fi
echo "Checking evigene environment (${CONDA_PREFIX:-no conda prefix})"

missing=0
for tool in "${REQUIRED[@]}"; do
    if command -v "${tool}" >/dev/null 2>&1; then
        printf "  OK       %s\n" "${tool}"
    else
        printf "  MISSING  %s\n" "${tool}"; (( missing++ ))
    fi
done
for tool in "${OPTIONAL[@]}"; do
    if command -v "${tool}" >/dev/null 2>&1; then
        printf "  OK       %s (optional)\n" "${tool}"
    else
        printf "  absent   %s (optional; only needed with --assemblers transabyss)\n" "${tool}"
    fi
done

echo ""
if (( missing == 0 )); then
    echo "All required tools found."
else
    echo "${missing} required tool(s) missing."
    exit 1
fi
```