# Library Type: Paired vs Unpaired Reads and Strandedness
Two properties of an RNA-seq library affect how it should be assembled, and both are worth settling **before** you run the assembly scripts:

1. **Layout:** whether the reads are **paired** (R1 and R2 from the same fragment) or **unpaired** (a single read with no mate).
2. **Strandedness:** whether the reads keep track of which strand of the original RNA they came from.

The scripts assume **paired-end, unstranded** reads unless told otherwise. Unpaired reads are detected and used automatically where the assembler allows it. Strandedness is **never** assumed, and has to be set by you.

---

## Paired vs unpaired reads

### Where unpaired reads come from
- **Trimming.** When one read of a pair is discarded (too short, low quality), its mate survives alone as an unpaired or "orphan" read. Trimmers usually write these to separate files.
- **Single-end sequencing.** Some datasets, especially older ones, were never paired.

Paired reads carry extra information that assemblers use to resolve repeats and isoforms, so they are the main input. Unpaired reads add coverage and are worth including when the assembler allows it.

### How unpaired files are detected
A read file counts as unpaired when its name, after the sample name, contains `unpaired`, `orphan` or `single` anywhere, or ends in `_SE`, `_U`, `_1U` or `_2U` just before the extension (`.fq`, `.fastq`, optionally `.gz`). For example, `Bp1_R1_unpaired.fq.gz` and `Bp1_1U.fq.gz` are unpaired, while `Bp1_SE_R1.fastq.gz` is not.

- Unpaired-looking files are never picked as R1 or R2.
- Detection happens in the `-i` input directory **only**. If you point the launcher at a normalized directory that doesn't contain the orphan files, they won't be found.
- Each group's manifest lists them as `U=` lines. If they were found, they appear in the launcher's resource table.
- `--no-unpaired` turns detection off.

### What each assembler does with them

| Assembler | Paired reads | Unpaired reads |
|---|---|---|
| **rnaSPAdes** | `--pe1-1` / `--pe1-2` | `-s <file>`, one per file, used alongside the pairs |
| **RNA-Bloom** | `-left` / `-right` | `-sef <files>`, alongside the pairs or on their own |
| **Trans-ABySS** | one `--pe R1 R2 R1 R2 ...` with all pairs | `--se <files>`, used when building the graph |
| **Trinity** | `--left` / `--right` | **cannot be mixed with pairs** (see below) |

Unpaired-only groups (no pairs at all) are supported by the pipeline scripts.

> **Trans-ABySS and `--pe`.** Repeating `--pe` once per replicate makes only the **last** replicate count. All pairs must go after a single `--pe`, which the script now does. Any Trans-ABySS assembly made earlier from a group with two or more replicates used only the last replicate and should be redone.

### Trinity cannot mix paired and unpaired reads
Trinity stops with `Error, cannot mix PE and SE reads by using --left, --right, and --single` (checked on Trinity 2.15.2). So Trinity runs on **either** paired reads **or** unpaired reads, never both in one run.

In the pipeline (`launch_parallel_assemblies.sh`):

| Group has | Assembler `trinity` | Assembler `trinity_unpaired` |
|---|---|---|
| pairs only | pairs | not applicable |
| pairs + unpaired | **pairs only**; the unpaired files are skipped with a warning | **unpaired only** (`--single`) |
| unpaired only | unpaired (`--single`), automatically | not needed |

- The warning appears in the launcher's resource table before you confirm, and again in the Trinity job log, along with the command to assemble the skipped reads.
- `trinity_unpaired` is a **separate job** (`trinityU_<group>`) with its own outputs, so it never collides with the paired run: `evigene_input/<group>.trinity_unpaired.fasta`, with FASTA headers prefixed `trinity_unpaired_<group>`.
- To include it, add it to `--assemblers`:
  ```bash
  --assemblers trinity,trinity_unpaired,rnaspades,rnabloom,transabyss
  ```
  Groups without both pairs and unpaired reads show `n/a` for that row.
- The other assemblers still use the unpaired reads, and EvidentialGene merges everything, so skipped reads still reach the final transcript set.

For the standalone `trinity_assembly.slurm`, the default is paired reads only. Add `-u` to assemble **only** the unpaired reads:

```bash
sbatch --account=allard_coa431 trinity_assembly.slurm \
    -f <trimmed_dir> -o <out_dir>/trinity -s <sample_list> -b /n/scratch/users/${USER:0:1}/${USER}

# unpaired reads only (separate run; outputs are named Trinity_unpaired.*)
sbatch --account=allard_coa431 trinity_assembly.slurm \
    -f <trimmed_dir> -o <out_dir>/trinity -s <out_dir>/trinity/unpaired_samples.txt -b /n/scratch/users/${USER:0:1}/${USER} -u
```

The paired run writes `unpaired_samples.txt` (the samples that have unpaired files) when it finds any. With `-u`, every sample in the list must have at least one unpaired file.

### Notes on unpaired reads
- **Resource estimates** count the unpaired files too. Estimates for paired-only Trinity run slightly high, and `trinity_unpaired` is over-allocated, so lower it with `--mem-override trinity_unpaired:<group>=<GB>`.
- **Resuming.** Trinity, rnaSPAdes and Trans-ABySS reuse earlier partial work as it is. If a group was started before unpaired support, delete its scratch directory to include the unpaired reads. The job logs warn about this. RNA-Bloom doesn't resume, so it's unaffected.
- **Finished assemblies are skipped.** To redo one, delete its `evigene_input/<group>.<assembler>.fasta` and `checkpoints/<group>/<assembler>.done`.

---

## Strandedness

### What it is
In a **stranded** library, the read sequence tells you which strand of the original RNA it came from, so the assembler can tell a gene from an overlapping antisense transcript. In an **unstranded** library, reads come from either strand with equal probability.

For paired reads, stranded libraries are named by the orientation of R1 and R2 relative to the transcript. **F** means the read matches the RNA (sense), and **R** means it is the reverse complement (antisense). The first letter is R1 and the second is R2:

| Type | R1 | R2 | Typical protocols |
|---|---|---|---|
| **RF** | antisense | sense | dUTP protocols: TruSeq Stranded mRNA, TruSeq Stranded Total RNA, NEBNext Ultra Directional, most modern kits |
| **FR** | sense | antisense | ligation-based directional protocols (older, uncommon) |
| unstranded | either | either | original TruSeq RNA, most older kits |

Other tools use different names for the same thing:

| Trinity | HISAT2 | featureCounts `-s` | Salmon |
|---|---|---|---|
| `RF` | `RF` | `2` | `ISR` |
| `FR` | `FR` | `1` | `ISF` |
| unstranded | (no option) | `0` | `IU` |

### Don't infer strandedness from the kit name alone
"TruSeq" by itself doesn't tell you. The original **TruSeq RNA** kit is unstranded, and **TruSeq Stranded** is stranded. Papers that used a stranded kit usually say "stranded", "directional" or "dUTP". A platform name such as "BGISEQ-500" names the sequencer, not the library prep, and BGI sells both types. Even with a stranded kit, submitted SRA files can have R1 and R2 swapped.

To find out:
1. Read the library-prep details in the paper's methods or the SRA run metadata.
2. Check the data itself with `check_strandedness.sh` (see its own page). It quantifies a read subsample with Salmon against an oriented reference and reports the matching flag.

### What happens if you get it wrong

| Reality | Run as | Result |
|---|---|---|
| stranded | unstranded | Works, but strand information is lost. Antisense and overlapping genes can be merged, and some contigs come out reverse-complemented. Usually a modest loss for protein-coding work. |
| unstranded | stranded | **Much worse.** About half the reads look wrongly oriented, and the assembly fragments badly. |
| `RF` | `FR` (or the reverse) | The same kind of damage. |

**When unsure, run unstranded.** It's the safe choice.

### Mixing stranded and unstranded libraries
The strand option applies to a whole assembler run, so you can't mix library types in one run. If your project has both:
- run everything as unstranded, which is valid for all reads but ignores the strand information, or
- put the stranded and unstranded samples in separate groups or sample lists, assemble each with its own setting, and let EvidentialGene merge the results.

### What the scripts currently support
- **`trinity_assembly.slurm`** has `-S TYPE`, which passes `--SS_lib_type`:
  - paired reads: `-S RF` or `-S FR`
  - unpaired reads (with `-u`): `-S F` or `-S R`
  - no `-S`: unstranded.
- **The pipeline scripts** (`launch_parallel_assemblies.sh`, `run_trinity.sh`, `run_rnaspades.sh`, `run_rnabloom.sh`, `run_transabyss.sh`) **do not have strand options yet.** They run unstranded, and each job log states this (`Library type: UNSTRANDED assumed`). Don't use them for stranded data if strand information matters to you.

A stranded rerun has its own scratch directory, but it writes the same `Trinity.fasta` name, so use a different `-o` to keep an unstranded result.

### Strandedness and unpaired reads
Strandedness is a property of the **library**, so orphans from a library follow the same rule as its pairs. In an RF library, R1 is antisense and R2 is sense, so:

| Paired result | R1-derived orphans | R2-derived orphans |
|---|---|---|
| unstranded | no flag | no flag |
| `RF` | `-S R` | `-S F` |
| `FR` | `-S F` | `-S R` |

Trinity applies **one** setting to a whole run, so R1-derived and R2-derived orphans can't go in the same stranded run. `trinity_assembly.slurm -u -S ...` reads the file names (`_R1_`/`_1U` vs `_R2_`/`_2U`) and refuses to run if both kinds are present. If the names don't say, it warns that it can't verify orientation. Assemble the two kinds in separate runs, or leave one out.

---

## Choosing settings

| Question | How to answer it | If yes | If no |
|---|---|---|---|
| Does my data have unpaired reads? | Check the launcher's resource table and the manifests | Include `trinity_unpaired` for groups that also have pairs | Nothing to do |
| Is my library stranded? | Methods or SRA metadata; `check_strandedness.sh` | Use `trinity_assembly.slurm -S RF` (or `FR`) | Don't pass `-S` |
| Is the library mixed, with both kinds in one project? | Run the strandedness check on each sample | Split by type, or run everything unstranded | One setting for all |
| Not sure? | | Run unstranded | |

A reasonable order for a new dataset:
1. Assemble unstranded.
2. Run EvidentialGene.
3. Run `check_strandedness.sh` against its `okay.mrna`.
4. Rerun the assembly with `-S` only if the data turns out to be stranded.

## Example

```bash
PIPE=/n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly
TRIM=/n/data1/hms/cellbio/allard/lab/Owen/SRA_files/PRJNA1172737/trimmed
SCR=/n/scratch/users/${USER:0:1}/${USER}

# 1. Preview what the pipeline finds (answer n at the prompt): look for the NOTE lines
#    about unpaired files and the trinity_unpaired rows
echo n | bash ${PIPE}/evigene/launch_parallel_assemblies.sh \
    -i ${TRIM} -o ${TRIM}/assemblies -w ${SCR} \
    --assemblers trinity,trinity_unpaired,rnaspades,rnabloom,transabyss

# 2. Pipeline run, unpaired reads included
bash ${PIPE}/evigene/launch_parallel_assemblies.sh \
    -i ${TRIM} -o ${TRIM}/assemblies -w ${SCR} \
    --assemblers trinity,trinity_unpaired,rnaspades,rnabloom,transabyss

# 3. Standalone Trinity: paired reads, unstranded
sbatch --account=allard_coa431 ${PIPE}/trinity_assembly.slurm \
    -f ${TRIM} -o ${TRIM}/trinity -s ${TRIM}/sample_list.txt -b ${SCR}

# 4. Standalone Trinity: stranded (dUTP) paired reads, in a separate output directory
sbatch --account=allard_coa431 ${PIPE}/trinity_assembly.slurm \
    -f ${TRIM} -o ${TRIM}/trinity_stranded -s ${TRIM}/sample_list.txt -b ${SCR} -S RF

# 5. Standalone Trinity: unpaired reads only, stranded (R1-derived orphans of a dUTP library)
sbatch --account=allard_coa431 ${PIPE}/trinity_assembly.slurm \
    -f ${TRIM} -o ${TRIM}/trinity_stranded -s ${TRIM}/trinity_stranded/unpaired_samples.txt -b ${SCR} -u -S R
```