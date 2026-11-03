These instructions are provided as an *alternative to using the pipeline scripts* so that you can understand what is going on under the hood and so that you can run these programs yourself. You do no need to follow these instructions if you already ran step [[01 Map Reads to Reference]]

## Map to *de novo* Transcriptome

<!-- TODO: add de novo transcriptome instructions -->

## Map to genome
### Set up Genome for STAR
```bash
# start an interactive session
run_interactive

# activate env
conda activate transcriptomes

# check the gff file
head -5 genomic.gff
```

If the header says `##gff-version 3` (NCBI files do), convert it to GTF:

```bash
# Convert GFF3 to GTF
gffread genomic.gff -T -o genomic.gtf
```

Check how big your genome is. This determines which settings to use below.
```bash
grep -v ">" GCA_033675545.1_ASM3367554v1_genomic.fna | tr -d '\n\r ' | wc -c | awk '{printf "%.2f Mb\n", $1/1000000}'
```

Next, build the index. **Update the code below with your own file names.** The command creates the `STAR_index` dir in the parent folder (here, `eclarki`).

`--sjdbOverhang` should be (read length − 1). `99` is correct for 100 bp reads, so change it if your reads are a different length.

```bash
STAR --runMode genomeGenerate \
     --genomeDir ../STAR_index \
     --genomeFastaFiles GCA_033675545.1_ASM3367554v1_genomic.fna \
     --sjdbGTFfile genomic.gtf \
     --sjdbOverhang 99 \
     --runThreadN 8
```

If you don't want to convert your GFF, STAR can also read it directly with an extra parameter:
```bash
STAR --runMode genomeGenerate \
     --genomeDir ../STAR_index \
     --genomeFastaFiles GCA_033675545.1_ASM3367554v1_genomic.fna \
     --sjdbGTFfile genomic.gff \
     --sjdbGTFtagExonParentTranscript Parent \
     --sjdbOverhang 99 \
     --runThreadN 8
```
> Note: converting to GTF (above) is the more reliable route, especially if you want gene-level counts with `--quantMode GeneCounts`.

### Run indexing as a batch job
Make your `star_index.sh` file with your chosen approach and file names.
- These settings are good for a medium-sized genome (500 Mb to 2 Gb)
- For >2 Gb use 16 CPUs and 64G of mem
- Smaller genomes need special settings (see the section at the end of this doc)

```bash
#!/bin/bash
#SBATCH --job-name=STAR_index
#SBATCH --output=star_index_%j.log
#SBATCH --error=star_index_%j.err
#SBATCH --time=02:00:00
#SBATCH --mem=32G
#SBATCH --cpus-per-task=12
#SBATCH --partition=short

# Load STAR
source ~/miniconda3/etc/profile.d/conda.sh
conda activate transcriptomes

# Run STAR genome indexing
STAR --runMode genomeGenerate \
     --genomeDir ../STAR_index \
     --genomeFastaFiles GCA_033675545.1_ASM3367554v1_genomic.fna \
     --sjdbGTFfile genomic.gtf \
     --sjdbOverhang 99 \
     --runThreadN ${SLURM_CPUS_PER_TASK}

echo "STAR indexing finished. Check the log to confirm it completed without errors."
```

And run
```bash
# run
sbatch star_index.sh

# monitor
squeue -u $USER

# watch log
tail -f star_index_*.log
```

## Count Reads using Reference Genome
Make a list of your target samples. Run this in the directory containing your trimmed reads.
```bash
# example if all samples are the same organism
ls *_R1_*.fq.gz | sed 's/_R1_.*//' > tomap.txt

# example if you need to exclude some, e.g. here I only keep files beginning
# with "Ec", which are my Elysia clarki samples
ls Ec*_R1_*.fq.gz | sed 's/_R1_.*//' > tomap.txt
```

Make your `star_map.sh` file. **Update `STAR_INDEX`, `TRIM_DIR`, and the read-file suffixes to match your own data.**
```bash
#!/bin/bash
#SBATCH --job-name=STAR_align
#SBATCH --output=logs/STAR_%A_%a.out
#SBATCH --error=logs/STAR_%A_%a.err
#SBATCH --cpus-per-task=16
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --partition=short

# Load STAR
source ~/miniconda3/etc/profile.d/conda.sh
conda activate transcriptomes

# ---- UPDATE THESE ----
STAR_INDEX="/n/data1/hms/cellbio/allard/lab/elissa/genomes/eclarki/STAR_index"
TRIM_DIR="/n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/00_fastq/trimmed"
SAMPLE_LIST="tomap.txt"   # One sample name per line
OUT_DIR="STAR_mapped"
# ----------------------

THREADS=${SLURM_CPUS_PER_TASK}

mkdir -p ${OUT_DIR}

# Get sample name for this array task
SAMPLE=$(sed -n "${SLURM_ARRAY_TASK_ID}p" ${SAMPLE_LIST})

READ1="${TRIM_DIR}/${SAMPLE}_R1_001_val_1.fq.gz"
READ2="${TRIM_DIR}/${SAMPLE}_R2_001_val_2.fq.gz"

STAR --genomeDir ${STAR_INDEX} \
     --readFilesIn ${READ1} ${READ2} \
     --readFilesCommand zcat \
     --runThreadN ${THREADS} \
     --outFileNamePrefix ${OUT_DIR}/${SAMPLE}_ \
     --outSAMtype BAM SortedByCoordinate \
     --outSAMunmapped Within \
     --outSAMattributes Standard \
     --quantMode GeneCounts
```

Run with (the `logs` directory must exist **before** you submit, or the job will fail without any output):
```bash
mkdir -p logs
sbatch --array=1-$(wc -l < tomap.txt) star_map.sh
```

Per-sample gene counts are written to `STAR_mapped/<sample>_ReadsPerGene.out.tab`.

## Reference Scripts for Special Cases
### STAR settings for small genomes
```bash
#!/bin/bash
#SBATCH --job-name=STAR_index_small
#SBATCH --output=star_index_%j.log
#SBATCH --error=star_index_%j.err
#SBATCH --time=01:00:00
#SBATCH --mem=16G
#SBATCH --cpus-per-task=8
#SBATCH --partition=short

source ~/miniconda3/etc/profile.d/conda.sh
conda activate transcriptomes

cd /path/to/your/data

STAR --runMode genomeGenerate \
     --genomeDir ../STAR_index \
     --genomeFastaFiles GCA_033675545.1_ASM3367554v1_genomic.fna \
     --sjdbGTFfile genomic.gtf \
     --sjdbOverhang 99 \
     --runThreadN ${SLURM_CPUS_PER_TASK} \
     --genomeSAindexNbases 10 \
     --genomeChrBinNbits 12 \
     --limitGenomeGenerateRAM 15000000000
```