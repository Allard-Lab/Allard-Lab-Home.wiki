# *De Novo* Assembly with Trinity
This page has instructions for performing a **Trinity-only** de novo transcriptome assembly. If you are unsure whether this is the approach you want, [go back to decide which approach to use](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/Transcriptome%20Assembly%20Workflow.md).

## Making the Sample List
You will need to create a list of samples that will help the script figure out which files to pool. For example, if my input reads look like this (three replicates of two samples):
```
Ec1MS1_filtered_R1.fastq.gz  EcWF1_filtered_R1.fastq.gz
Ec1MS1_filtered_R2.fastq.gz  EcWF1_filtered_R2.fastq.gz
Ec1MS2_filtered_R1.fastq.gz  EcWF2_filtered_R1.fastq.gz
Ec1MS2_filtered_R2.fastq.gz  EcWF2_filtered_R2.fastq.gz
Ec1MS3_filtered_R1.fastq.gz  EcWF3_filtered_R1.fastq.gz
Ec1MS3_filtered_R2.fastq.gz  EcWF3_filtered_R2.fastq.gz
```

Then my sample list (sample_list.txt) looks like this:
```
Ec1MS
EcWF
```

You can use a command to do this for you using a common string:
```bash
ls <STRING>*_R1_*.fq.gz | xargs -n 1 basename | sed 's/_R1_.*//' > sample_list.txt
```

For example since all my samples have "Ec" in common, I can run:
```bash
#create a list of samples
ls Ec*_R1_*.fq.gz | xargs -n 1 basename | sed 's/_R1_.*//' > sample_list.txt
```

## Run the Assembly

### Running on Scratch with Restart
The following script uses Trinity installed in the Allard Lab Singularity container. It also uses scratch space instead of your lab directory. It will also allow Trinity to restart if it fails or is interrupted. To restart, simply run the same command that you used for the first run. At the bottom of this page is a more general script that will run Trinity from a conda install, output to your current working directory without utilizing scratch. 

```less
Usage: sbatch trinity_assembly.slurm -f trim_dir -o out_dir [-b scratch_base] [-s sample_list]

Options:
  -f  Directory containing trimmed FASTQ files     (required)
  -o  Output directory for final assembly          (required)
  -b  Base scratch directory                       (default: /n/scratch/users/<u>/<username>)
  -s  File listing sample names (one per line)     (default: sample_list.txt)

FASTQ file detection:
  Files are matched using the pattern: *${SAMPLE}*_R1_* and *${SAMPLE}*_R2_*
  Anything before, after, or between the sample name and R1/R2 tag is allowed.
  Supported extensions: .fq  .fastq  .fq.gz  .fastq.gz

Restart behavior:
  If the job times out before finishing, resubmit the exact same command.
  Trinity will resume from the last checkpoint saved in scratch.
  Files already copied to scratch will not be re-copied.

Resources (override on command line if needed):
  --cpus-per-task=20  --mem=225G  --time=10-00:00:00  --partition=long
  e.g.: sbatch --mem=400G trinity_assembly.slurm -f ...
```

#### Example:
```
#run the script
sbatch /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/trinity_assembly.slurm \
/n/data1/hms/cellbio/allard/lab/elissa/2025Dec_berghia_transcriptome/trimmed/ \
/n/data1/hms/cellbio/allard/lab/elissa/2025Dec_berghia_transcriptome/trimmed/Trinity

# Example with all options
sbatch /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/trinity_assembly.slurm \
/n/data1/hms/cellbio/allard/lab/elissa/2025Dec_berghia_transcriptome/trimmed/ \
/n/data1/hms/cellbio/allard/lab/elissa/2025Dec_berghia_transcriptome/trimmed/Trinity \
/n/scratch/users/e/els8255 \
/n/data1/hms/cellbio/allard/lab/elissa/2025Dec_berghia_transcriptome/trimmed/sample_list.txt
```

---

### Simple Trinity Script
Vanilla run of Trinity (using Trinity installed in `transcriptomes` env), will save files in the current working directory. 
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
#SBATCH --mail-user=elissa_sorojsrisom@hms.harvard.edu

# Load Trinity
source ~/miniconda3/etc/profile.d/conda.sh
conda activate transcriptomes

TRIM_DIR="/n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/00_fastq/trimmed"
OUT_DIR="Trinity_assembly"
SAMPLE_LIST="toassemble.txt"
THREADS=20
MAX_MEMORY="225G"

mkdir -p logs ${OUT_DIR}

echo "Starting Trinity assembly"
echo "Date: $(date)"
echo "CPUs: ${THREADS}"
echo "Memory: ${MAX_MEMORY}"

# Build comma-separated lists of left and right reads
LEFT_READS=""
RIGHT_READS=""

while read SAMPLE; do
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
done < ${SAMPLE_LIST}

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
        --full_cleanup

echo ""
echo "Trinity assembly complete"
echo "Date: $(date)"
echo "Final assembly: ${OUT_DIR}/Trinity.fasta"

# Assembly stats 
if [[ -f "${OUT_DIR}/Trinity.fasta" ]]; then 
    echo "" 
    echo "Total transcripts: $(grep -c ">" ${OUT_DIR}/Trinity.fasta)" 
fi
```

And run
```bash
#submit
sbatch trinity.sh

#keep an eye on it
squeue -u $USER

#check the log
tail -f logs/trinity_*.out

#when done, look at statistics
$TRINITY_HOME/util/TrinityStats.pl Trinity.fasta
```
