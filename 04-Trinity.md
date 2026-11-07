# *De Novo* Assembly with Trinity
This page has instructions for performing a **Trinity-only** de novo transcriptome assembly. If you are unsure whether this is the approach you want, [[go back to decide which approach to use|Workflow Overview]].

There are two scripts:
- **Scratch + restart script** (`trinity_assembly.slurm`, recommended): Trinity runs from the Allard Lab Singularity container, does its heavy I/O on scratch, and resumes automatically if the job times out.
- **Simple script** (at the bottom): Trinity from the `transcriptomes` conda env, with output in your working directory.

## Making the Sample List
The sample list has **one line per sequencing library (each replicate gets its own line)**. The script uses each name to find that library's R1 and R2 files. Every name must match exactly one R1 and one R2 file.

For example, if my trimmed reads look like this (three replicates of two samples):
```
Ec1MS1_filtered_R1.fastq.gz  EcWF1_filtered_R1.fastq.gz
Ec1MS1_filtered_R2.fastq.gz  EcWF1_filtered_R2.fastq.gz
Ec1MS2_filtered_R1.fastq.gz  EcWF2_filtered_R1.fastq.gz
Ec1MS2_filtered_R2.fastq.gz  EcWF2_filtered_R2.fastq.gz
Ec1MS3_filtered_R1.fastq.gz  EcWF3_filtered_R1.fastq.gz
Ec1MS3_filtered_R2.fastq.gz  EcWF3_filtered_R2.fastq.gz
```

then `sample_list.txt` is:
```
Ec1MS1_filtered
Ec1MS2_filtered
Ec1MS3_filtered
EcWF1_filtered
EcWF2_filtered
EcWF3_filtered
```
(Shorter names such as `Ec1MS1` work too, as long as they match only one library.)

You can generate the list from a string your files have in common. Run this inside the reads directory:
```bash
ls <STRING>*_R1[_.]*f*q* | sed -E 's/_R1[._].*//' > sample_list.txt

# e.g. all my samples start with "Ec":
ls Ec*_R1[_.]*f*q* | sed -E 's/_R1[._].*//' > sample_list.txt
```
Always check the result: `cat sample_list.txt`.

**How files are matched** (for each sample name):
- extension is `.fq`, `.fastq`, `.fq.gz` or `.fastq.gz`
- filename contains `_R1_` or `_R1.` (and `_R2_` or `_R2.`)
- the sample name appears as a **whole token**: at the start of the filename or after a non-alphanumeric character, and followed by a non-alphanumeric character. `S1` matches `S1_R1_001.fq.gz` but not `S10_R1_001.fq.gz`.
- If a name matches zero files, or more than one R1/R2 file, the job stops with an error before running Trinity. For multi-lane data, merge the lanes first.

Windows line endings, blank lines, leading/trailing spaces and `#` comment lines in the list are handled.

## Run the Assembly (scratch + restart)

```bash
sbatch /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/trinity_assembly.slurm \
    -f /path/to/trimmed_reads \
    -o /path/to/Trinity_output \
    -s /path/to/sample_list.txt
```

All inputs are **flags**; positional arguments are rejected.

| Flag | Meaning | Default |
|---|---|---|
| `-f DIR` | directory with trimmed FASTQ files | **required** |
| `-o DIR` | output directory for the final assembly | **required** |
| `-s FILE` | sample list | `sample_list.txt` |
| `-b DIR` | base scratch directory | `/n/scratch/users/<u>/<username>` |
| `-n NAME` | name of the scratch work dir | hash of `-f`, `-o`, and the sample list |
| `-c INT` | Trinity `--normalize_max_read_cov` | Trinity's default (200) |

Example with all options:
```bash
sbatch /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/trinity_assembly.slurm \
    -f /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_berghia_transcriptome/trimmed/ \
    -o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_berghia_transcriptome/trimmed/Trinity \
    -b /n/scratch/users/e/els8255 \
    -s /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_berghia_transcriptome/trimmed/sample_list.txt \
    -c 50
```

**Resources.** Defaults are 20 CPUs, 225 GB, 10 days, `long` partition. Override with `sbatch` options placed *before* the script name:
```bash
sbatch --mem=400G --time=7-00:00:00 /n/.../trinity_assembly.slurm -f ... -o ...
```
Trinity's thread count and `--max_memory` are taken from the Slurm allocation (`--max_memory` is 90% of `--mem`).

**Where things go**
- Log: `<out_dir>/logs/trinity_<timestamp>_<jobid>.log`. Almost all output goes here, not to `slurm-<jobid>.out`. Argument errors (before logging starts) appear in `slurm-<jobid>.out` in the directory you submitted from.
- Scratch work dir: `<scratch_base>/trinity_<name>/`, which holds the copied reads and Trinity's intermediate files.
- Final results, copied to `<out_dir>`: `Trinity.fasta`, `Trinity.fasta.gene_trans_map`, `Trinity.timing`.
- You get an e-mail if the job fails (requires a `~/.forward` file).

**Restarting.** If the job times out, is cancelled, or runs out of memory, the log ends with the exact command to resubmit. Re-running the **same command** resumes from Trinity's last checkpoint, and reads already on scratch are not re-copied. If it ran out of memory, resubmit with a larger `--mem`. The job refuses to resume if the input files no longer match what the work dir was built from; in that case delete the work dir or choose a new `-n`.

**Cleanup and scratch policy.** After checking your assembly (`TrinityStats` output is at the end of the log), delete the work dir (the command is printed in the log). Scratch is purged after a period of inactivity (check the current HMS policy), so don't leave a half-finished assembly there for weeks.

### Troubleshooting
| Symptom | Likely cause |
|---|---|
| "-f and -o are required" or "unexpected positional argument" | flags missing, or old positional-style command used |
| "no R1/R2 pair found for sample X" | name in the list doesn't match the filenames (check delimiters, `_R1_`/`_R1.` tag, extension) |
| "N R1 files match sample X" | name too generic, or multi-lane files; make it more specific or merge lanes |
| "Input files differ from those used to create this scratch work dir" | same `-n` reused with different reads; delete the work dir or change `-n` |
| OOM / killed | resubmit with larger `--mem` |

## Simple Trinity Script (conda)
A vanilla run using the Trinity in the `transcriptomes` env. Results are written to your working directory, with no scratch usage.

```bash
#!/bin/bash
#SBATCH --job-name=Trinity_assembly
#SBATCH --output=logs/trinity_%j.out
#SBATCH --error=logs/trinity_%j.err
#SBATCH --cpus-per-task=20
#SBATCH --mem=225G
#SBATCH --time=5-00:00:00
#SBATCH --partition=medium
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=YOUR_EMAIL@hms.harvard.edu

# NOTE: run `mkdir -p logs` BEFORE sbatch, or the job fails without a log.

# Load Trinity
source ~/miniconda3/etc/profile.d/conda.sh
conda activate transcriptomes

TRIM_DIR="/path/to/trimmed"
OUT_DIR="Trinity_assembly"
SAMPLE_LIST="sample_list.txt"
THREADS=20
MAX_MEMORY="225G"

mkdir -p ${OUT_DIR}

echo "Starting Trinity assembly"
echo "Date: $(date)"
echo "CPUs: ${THREADS}"
echo "Memory: ${MAX_MEMORY}"

# Build comma-separated lists of left and right reads
LEFT_READS=""
RIGHT_READS=""

# tr strips Windows line endings; the "|| [[ -n ... ]]" keeps the last line
# even if the file has no trailing newline
while read -r SAMPLE || [[ -n "$SAMPLE" ]]; do
    [[ -z "$SAMPLE" ]] && continue

    R1="${TRIM_DIR}/${SAMPLE}_R1_001_val_1.fq.gz"
    R2="${TRIM_DIR}/${SAMPLE}_R2_001_val_2.fq.gz"

    if [[ -f "$R1" ]] && [[ -f "$R2" ]]; then
        if [[ -z "$LEFT_READS" ]]; then
            LEFT_READS="$R1"
            RIGHT_READS="$R2"
        else
            LEFT_READS="${LEFT_READS},${R1}"
            RIGHT_READS="${RIGHT_READS},${R2}"
        fi
        echo "Added: ${SAMPLE}"
    else
        echo "WARNING: Missing files for ${SAMPLE}"
    fi
done < <(tr -d '\r' < ${SAMPLE_LIST})

# Stop here if no reads were found
if [[ -z "$LEFT_READS" ]]; then
    echo "ERROR: No read pairs found. Check TRIM_DIR, SAMPLE_LIST, and filenames."
    exit 1
fi

echo ""
echo "Total samples: $(echo $LEFT_READS | tr ',' '\n' | wc -l)"
echo ""

# Run Trinity - high quality with normalization
Trinity --seqType fq \
        --left ${LEFT_READS} \
        --right ${RIGHT_READS} \
        --CPU ${THREADS} \
        --max_memory ${MAX_MEMORY} \
        --output ${OUT_DIR} \
        --normalize_max_read_cov 50 \
        --full_cleanup \
    || { echo "ERROR: Trinity failed"; exit 1; }

echo ""
echo "Trinity assembly complete"
echo "Date: $(date)"
# --full_cleanup removes ${OUT_DIR} and leaves the result next to it
echo "Final assembly: ${OUT_DIR}.Trinity.fasta"

# Assembly stats
if [[ -f "${OUT_DIR}.Trinity.fasta" ]]; then
    echo ""
    echo "Total transcripts: $(grep -c ">" ${OUT_DIR}.Trinity.fasta)"
fi
```

1. Copy `basic_trinity_sbatch.slurm` (script above) to your project directory.
2. Edit the **EDIT THESE** block at the top: reads directory, sample list, and the exact filename suffixes (`R1_SUFFIX`/`R2_SUFFIX`; the defaults are for Trim Galore output `_R1_001_val_1.fq.gz`). Also edit `--mail-user` (and `--account` if your lab requires it).
3. The sample list is the same format as above, but the names are used literally: the script looks for `<TRIM_DIR>/<sample><R1_SUFFIX>`. Whole file names are not needed, only the part before the suffix.

```bash
sbatch trinity_simple.sh

squeue -u $USER                    # watch the job
tail -f trinity_<jobid>.out        # follow progress

# when done
less trinity_assembly/Trinity.fasta
```
The script stops with an error if no reads are found, if any sample is missing files, or if Trinity fails, so a "complete" message at the end can be trusted. If it times out, resubmit the same script and Trinity resumes from its checkpoints. By default it does **not** use `--full_cleanup` (that flag deletes the output directory and leaves only `<out_dir>.Trinity.fasta`).