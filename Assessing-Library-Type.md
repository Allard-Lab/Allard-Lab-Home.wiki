# Checking Library Strandedness with Salmon
Before assembling, it helps to know whether your RNA-seq libraries are **stranded** (the reads keep track of which strand of the original RNA they came from) or **unstranded**. The kit name in a paper often doesn't settle this. For example, "Illumina TruSeq" covers both the unstranded and the stranded kits.

`check_strandedness.sh` infers the library type from the data itself. It takes the first N read pairs of each sample, quantifies them with `salmon quant -l A` (Salmon's automatic library-type detection) against a reference whose transcript orientation is known, and counts how many fragments align in each orientation. It then reports the matching `-S` setting for `trinity_assembly.slurm`.

**How the call is made:**

- Salmon assigns each fragment to a library-type class. For paired-end reads the two classes that matter are `ISF` (R1 forward) and `ISR` (R1 reverse).
- The script computes `frac_reverse = ISR / (ISF + ISR)`.
  - A value near **1** means R1 is the reverse complement of the transcript, which is **RF** (dUTP-type libraries, e.g. TruSeq Stranded mRNA).
  - A value near **0** means **FR**.
  - A value near **0.5** means the library is **unstranded**.

**Practical consequences:**

- **The reference must have a known orientation.** Raw assemblies from Trinity, rnaSPAdes and similar tools have contigs in random orientation, so even a stranded library looks unstranded against them. Use an oriented reference instead: EvidentialGene's `okayset/*.okay.mrna` (which should be oriented along the coding sequence; check this for your run) or the transcriptome or CDS set of a closely related species.
- This leads to a workflow: assemble unstranded first, run EvidentialGene, run this check against its output, and **rerun the assembly with `-S` only if the data turns out to be stranded.**
- If the reference is oriented backwards, RF and FR are swapped.
- Declaring an unstranded library as stranded fragments the assembly badly, while assembling a stranded library as unstranded only loses strand information. When the result is unclear, treat the data as unstranded.

## Running the strandedness check
The script is located at:
`/n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/check_strandedness.sh`

### Requirements
1. **An oriented reference** (see above), as a FASTA file (`.gz` is fine). It should be the same species as your reads, or a close relative. If few reads map, the script cannot make a call.
2. **Salmon.** The script uses `salmon` from your `PATH`. If it isn't there, it tries `conda activate salmon` (change the environment name with `-e`). To create the environment:
   ```bash
   conda create -n salmon -c conda-forge -c bioconda salmon
   ```

### Making the Sample List
In directory mode (`-f`/`-s`) the script checks every sample separately. The sample list is the same file you give to `trinity_assembly.slurm`: one sample name per line. Blank lines and lines starting with `#` are ignored.
```
Ec1MS1
Ec1MS2
EcWF1
```

> **Names are matched as whole tokens, not prefixes.** The sample name must start the filename or follow a non-alphanumeric character, and must be followed by a non-alphanumeric character. `S1` does **not** match `S10_R1.fq.gz`.

Each sample needs **exactly one** R1 and one R2 file (`_R1_` or `_R1.` in the name, and likewise for R2). A sample with none, or with several, is skipped with a message. Files that look unpaired (`unpaired`, `orphan`, `single`, or ending in `_SE`, `_U`, `_1U`, `_2U`) are ignored. The script checks paired samples only.

### General notes
- Use complete (absolute) paths.
- **Slurm account:** the script does not set a default account, so add `--account=allard_coa431` (or your own) to `sbatch`.
- `-o` can be a scratch directory such as `/n/scratch/users/${USER:0:1}/${USER}/strand_check`. It holds the Salmon index and a small results folder for each sample, which you can delete afterwards.
- Run it as a Slurm job (`sbatch`) or on a compute node. Don't run it on a login node, because it builds a Salmon index.

---

```less
Usage: sbatch --account=ACCOUNT check_strandedness.sh -r REF.fa -o OUTDIR INPUT [options]

Required:
  -r  Oriented reference transcripts (FASTA, may be .gz)
  -o  Output directory (created if absent)

Input (choose one):
  -f DIR -s FILE   Directory of FASTQ files + sample list (one sample per line);
                   every sample is checked separately (paired samples only)
  -1 FILE -2 FILE  One paired-end sample
  -U FILE          One single-end/unpaired file

Options:
  -n  Read pairs (or reads) to subsample from the start of each file (default 500000)
  -t  Threads (default: Slurm allocation, or 4)
  -e  Conda environment containing salmon, used if salmon is not on PATH (default: salmon)
  -k  Salmon index k-mer size (default: Salmon's own; try 21-25 for short reads
      or a small reference)
  -h  Help

Output structure:
  <output_dir>/
  ├── strandedness_summary.tsv      ← one row per sample (the result)
  ├── salmon_index/                 ← built once, reused on reruns
  ├── index.log
  ├── .index_done                   ← marks the index as complete
  └── <sample>/
      ├── salmon.log
      └── quant/
          ├── lib_format_counts.json    ← the fragment counts the call is based on
          └── aux_info/meta_info.json

Resources:
  --cpus-per-task=4  --mem=16G  --time=2:00:00  --partition=short
  Exit status is 1 if any sample failed or was skipped.
```

---

### Reading the result
The script prints a table at the end and saves it as `strandedness_summary.tsv`:

| Column | Meaning |
|---|---|
| `sample` | Sample name (`input` in `-1/-2` and `-U` modes) |
| `layout` | `paired` or `single` |
| `fragments_used` | Fragments that aligned in a countable orientation (`forward` + `reverse`) |
| `forward` / `reverse` | `ISF` / `ISR` counts (paired) or `SF` / `SR` counts (single) |
| `frac_reverse` | `reverse / (forward + reverse)` |
| `pct_mapped` | Percent of the subsample that mapped (`NA` if Salmon doesn't report it) |
| `call` | The call (below) |
| `trinity_flag` | The `-S` option to use with `trinity_assembly.slurm` |

Spaces in the `call` and `trinity_flag` columns are written as underscores, e.g. `-S_RF`.

**Calls (paired reads):**

| `frac_reverse` | `call` | `trinity_flag` |
|---|---|---|
| ≥ 0.85 | `RF` (reverse/dUTP-type) | `-S RF` |
| ≤ 0.15 | `FR` | `-S FR` |
| 0.35 to 0.65 | `UNSTRANDED` | none |
| anything else | `AMBIGUOUS` | none (treat as unstranded and check the reference) |

For single-end input (`-U`) the calls are `R` and `F`, which correspond to `trinity_assembly.slurm -u -S R` and `-u -S F`.

> The cutoffs are heuristics chosen for this script, not Salmon thresholds.

**Other results:**

- `INSUFFICIENT_DATA`: fewer than 1000 fragments mapped in a countable orientation. This almost always means the reference is too different from your reads, or the subsample was too small. Check `pct_mapped` and `<sample>/salmon.log`, and try a larger `-n`.
- **`VERDICT: MIXED`**: the samples gave different calls. Don't use one `-S` for everything. Split the samples into separate sample lists by library type and assemble each with its own setting, or run everything unstranded.
- **`VERDICT: all usable samples agree`**: use the shown flag for every sample (or none, for `UNSTRANDED`).

### Using the result
Add the flag to your `trinity_assembly.slurm` command, and use a **different `-o`** so the stranded assembly doesn't overwrite an unstranded one:
```bash
sbatch --account=allard_coa431 trinity_assembly.slurm \
    -f <trimmed_dir> -o <trimmed_dir>/trinity_stranded -s <sample_list> \
    -b /n/scratch/users/${USER:0:1}/${USER} \
    -S RF
```

### Notes and caveats
- **Index reuse.** The Salmon index is built once per output directory and reused whenever the directory contains `.index_done`. If you change the reference, use a new `-o`, or delete `salmon_index/` and `.index_done`. Otherwise the old index is used silently.
- **Reruns.** Each sample's folder is wiped and recreated on a rerun. The summary file is rewritten every time.
- **Subsampling.** Only the first `-n` reads of each file are used (500,000 by default). This is plenty for strandedness, but reads at the start of a file are not guaranteed to be representative if the file is sorted.
- **Mixed kits in one project.** Each sample gets its own call, so samples prepared with different kits show up in the table. The script flags a mixed result and does not guess.
- **Untested statuses.** The script has not yet been run on real data here. If a run reports a missing key in `lib_format_counts.json`, check the file with `head -c 600 <output_dir>/<sample>/quant/lib_format_counts.json`, because Salmon's output keys may differ between versions.

---

## Example

```bash
PIPE=/n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly
TRIM=/n/data1/hms/cellbio/allard/lab/Owen/SRA_files/PRJNA1172737/trimmed

# oriented reference: EvidentialGene output from an unstranded assembly (edit this)
REF=/path/to/evigene/okayset/combined_assemblies.okay.mrna

# ----------------------------------------------------------------------
# Check every sample in a sample list
sbatch --account=allard_coa431 ${PIPE}/check_strandedness.sh \
    -r ${REF} \
    -o /n/scratch/users/${USER:0:1}/${USER}/strand_check \
    -f ${TRIM} \
    -s ${TRIM}/sample_list.txt

# ----------------------------------------------------------------------
# Check a single pair (run on a compute node, not a login node)
bash ${PIPE}/check_strandedness.sh \
    -r ${REF} \
    -o /n/scratch/users/${USER:0:1}/${USER}/strand_test \
    -1 ${TRIM}/sampleA_R1.fq.gz \
    -2 ${TRIM}/sampleA_R2.fq.gz

# ----------------------------------------------------------------------
# More reads, and a smaller index k-mer for a short-read / small reference
sbatch --account=allard_coa431 ${PIPE}/check_strandedness.sh \
    -r ${REF} -o /n/scratch/users/${USER:0:1}/${USER}/strand_check2 \
    -f ${TRIM} -s ${TRIM}/sample_list.txt \
    -n 1000000 -k 25

# ----------------------------------------------------------------------
# Look at the result
column -t -s $'\t' /n/scratch/users/${USER:0:1}/${USER}/strand_check/strandedness_summary.tsv
```