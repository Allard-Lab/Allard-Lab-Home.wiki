## Custom Aliases and Functions
Making these changes will add the following functions to your O2 account:
- on login, you will be taken directly to the lab folder rather than ending up in your home folder
- running the command `jobs` will display the same thing as `squeue -u $USER`, but you don't have to type out your username and it gives slightly longer jobname
- running the command `jobeff` will display a custom table that evaluates all your jobs from this week to help you tweak settings and improve efficiency (so you don't get angry emails)
- running the command `fairshare` will display your current fairshare allocation (FairShare value of 1=highest priority, 0=lowest)
- running the command `run_interactive` will start an interactive session with a default of 6GB of memory, 4 cpus, and 12 hours.
  - You can customize with `run_interactive <TIME> <MEM> <CPUS>`
  - e.g. `run_interactive 0-02:00 32G 8`
  - cannot exceed 12 hours, 250gb, 20 cpus. 
- running the command `count_reads(<FILE>)` will count the number of reads in a FASTA/FASTQ file (will take both uncompressed and .gz)
- running the command `untar(<FILE>)` will untar or untar and gunzip a file (because it's hard to remember the commands)


Open your bash configuration file :
```bash
# Edit the .bashrc file
nano ~/.bashrc
```

Add these to your source by pasting this at the end of the /bashrc file:
```bash
# this takes you to the lab folder on login
cd /n/data1/hms/cellbio/allard/lab/

# this sets your busco settings to stop it from downloading new databases every time
export BUSCO_CONFIG_FILE=/n/data1/hms/cellbio/allard/lab/databases/busco/busco_config.ini

# aliases run command when you type the alias and press enter at the command line
alias jobeff="/n/data1/hms/cellbio/allard/lab/utils/check_jobs_enhanced.sh"

alias jobs="squeue -u $USER -o '%.18i %.9P %.20j %.8u %.2t %.10M %.6D %R'"

alias fairshare='sshare -l --format=Account,User,RawShares,NormShares,RawUsage,NormUsage,EffectvUsage,FairShare,TRESRunMins | awk '\''NR<=2 || /'"$USER"'/'\'''

# Custom functions

# Count reads in FASTA/FASTQ files
count_reads() {
    if [ $# -eq 0 ]; then
        echo "Usage: count_reads <file> [file2 ...]"
        echo "       count_reads <wildcard>"
        return 1
    fi

    for file in "$@"; do
        if [ ! -f "$file" ]; then
            echo "Warning: '$file' not found or is not a regular file, skipping..."
            continue
        fi

        # Detect gzip by magic bytes
        # Use gzip -dc instead of zcat — zcat only decompresses the first stream
        # in multi-stream gzip files (common output from TrimGalore/cutadapt)
        if od -An -tx1 -N2 "$file" | grep -q "1f 8b"; then
            read_cmd="gzip -dc"
        else
            read_cmd="cat"
        fi

        first_char=$($read_cmd "$file" | head -c 1)

        if [[ "$first_char" == ">" ]]; then
            file_type="fasta"
        elif [[ "$first_char" == "@" ]]; then
            file_type="fastq"
        else
            echo "Warning: '$file' does not appear to be a FASTA or FASTQ file (first character: '$first_char'), skipping..."
            continue
        fi

        if [[ "$file_type" == "fasta" ]]; then
            count=$($read_cmd "$file" | grep -c "^>")
        elif [[ "$file_type" == "fastq" ]]; then
            count=$($read_cmd "$file" | awk 'NR % 4 == 1 {count++} END {print count}')
        fi

        printf "%s\t%s\n" "$file" "$count"
    done
}

#run an interactive session
run_interactive() {
    srun --pty -p interactive \
        -t "${1:-0-12:00}" \
        --cpus-per-task="${2:-8}" \
        --mem="${3:-16G}" \
        /bin/bash
}
#untar or untar.gz a file
untar() {
    if [ -z "$1" ]; then
        echo "Usage: untar <file.tar[.gz]>"
        return 1
    fi

    case "$1" in
        *.tar.gz|*.tgz)
            tar -xzvf "$1"
            ;;
        *.tar)
            tar -xvf "$1"
            ;;
        *)
            echo "untar: unsupported file type: $1"
            echo "Supports: .tar, .tar.gz, .tgz"
            return 1
            ;;
    esac
}
```

You can also add custom aliases that will take you to certain locations when you type the alias and press enter. For example, since I have O2 login and immediately take me to my lab folder instead of home, I've added the following aliases to my .bashrc:

```bash
alias home='cd ~'

alias lab='cd /n/data1/hms/cellbio/allard/lab/'

alias scratch='cd /n/scratch/users/${USER:0:1}/${USER}'
```

So when I type home and press `<enter>` I am taken to my home directory, and when I type lab and hit `<enter>` I'm taken back to the lab directory, etc. 

After you make edits to your `.bashrc`, you have to load the new settings for them to take effect during your current session:
```bash
# Reload with new settings
source ~/.bashrc
```