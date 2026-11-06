# Identifying & Removing Contamination with Kraken2

[Kraken2](https://github.com/DerrickWood/kraken2) is a python package that uses kmers to assign sequences or reads to a taxonomic group of origin. You can use it to classify reads before assembly (e.g. to check for the proportion of reads coming from a symbiont, for example, or from contamination). 

The most up-to-date kraken-related scripts are located at `/n/data1/hms/cellbio/allard/lab/pipelines/kraken`. 

## Running Kraken2

### Saving the sample_list.txt
The `run_kraken.slurm` run with the `-f` flag will accept a directory containing multiple samples as long as they are provided alongside a `sample_list.txt` in the same directory. You should provide the unique sample ID for each sample, one on each line. The script expects both forward and reverse reads for each sample, and will look for `_R1_` and `_R2_` patterns with your provided ID to identify forward and reverse files.

For example, if my files looks like this:
```less
Es001pB-UDI04_R1_001_val_1.fq.gz  Es002pB-UDI08_R1_001_val_1.fq.gz
Es001pB-UDI04_R2_001_val_2.fq.gz  Es002pB-UDI08_R2_001_val_2.fq.gz
```

Then my `sample_list.txt` will look like this:
```less
Es001pB-UDI04
Es002pB-UDI08
```

### Options
This script automatically runs kraken on every provided sample at three default condifence thresholds: 75%, 90%, and 95%. It will use the Elysia database located here: `/n/data1/hms/cellbio/allard/lab/databases/kraken/elysia_kraken_db` by default, which has the following kmer databases:
- Viruses
- Archaea
- Bacteria
- Deuterostomia
- Fungi
- Viridiplantae

This should be appropriate for most use cases. 

Script usage and options:
```less
Usage: sbatch run_kraken.sh [-f fastq_dir] [-s sample_list.txt] [-d db_path] [-c confidence] [-o output_dir] [-t threads]

Options:
  -f  Directory containing FASTQ files         (default: current directory)
  -s  File listing sample names (one per line)  (default: sample_list.txt)
  -d  Path to Kraken2 database                 (default: Allard Lab Elysia database)
  -c  Single confidence threshold (0.0-1.0)    (default: runs 0.75, 0.90, 0.95)
  -o  Output directory                          (default: FASTQ_DIR/kraken_out)
  -t  Threads per job                           (default: 4)

FASTQ file detection:
  Files are matched using the pattern: *${SAMPLE}*_R1_* and *${SAMPLE}*_R2_*
  Anything before, after, or between the sample name and R1/R2 tag is allowed.
  Supported extensions: .fq  .fastq  .fq.gz  .fastq.gz
```

### Example
```bash
# navigate to fastq directory
cd /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/trimmed

# make a list of all your unique samples
ls *fq.gz | sed -E 's/_(R1|R2).*//' | sort -u > sample_list.txt

# check the sample list - make sure it looks correct
cat sample_list.txt

# run kraken
sbatch /n/data1/hms/cellbio/allard/lab/pipelines/kraken/run_kraken.slurm -f .

# ----------------

# example of command with all options specified:
sbatch /n/data1/hms/cellbio/allard/lab/pipelines/kraken/run_kraken.slurm \
-f /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata \
-s /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/sample_list.txt \
-d /n/data1/hms/cellbio/allard/lab/databases/kraken/elysia_kraken_db \
-c 0.8,0.99 \
-o /n/data1/hms/cellbio/allard/lab/elissa/Azenta_Jun2026/00_fastq/subornata/kraken_out \
-t 8

```

## Filtering Reads