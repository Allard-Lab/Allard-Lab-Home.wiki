This guide covers the basic command-line tools you'll need to get started on the O2 cluster.

> **Important:** When you log in, you land on a **login node**. These are shared by many users, so don't run heavy computations there. Use `sbatch` or an interactive job (see [Running Jobs](#running-jobs)) instead.

---

## Table of Contents
1. [Connecting to O2](#connecting-to-o2)
2. [Navigating the File System](#navigating-the-file-system)
3. [Working with Files and Directories](#working-with-files-and-directories)
4. [Viewing File Contents](#viewing-file-contents)
5. [Editing Files with nano](#editing-files-with-nano)
6. [Using Software Modules](#using-software-modules)
7. [Running Jobs](#running-jobs)
8. [Checking on Your Jobs](#checking-on-your-jobs)
9. [Handy Tips](#handy-tips)

---

## Connecting to O2

From a terminal on your computer:

```bash
ssh your_username@o2.hms.harvard.edu
```

Replace `your_username` with your O2 username. You will be prompted for your password and two-factor authentication.

To disconnect:

```bash
exit
```

---

## Navigating the File System

| Command | What it does |
|---------|--------------|
| `pwd` | Print the directory you are currently in |
| `ls` | List files and folders in the current directory |
| `cd <directory>` | Change directory |

### `pwd`: where am I?
```bash
pwd
# /home/your_username
```

### `ls`: what's here?
```bash
ls              # basic listing
ls -l           # long format (permissions, owner, size, date)
ls -a           # include hidden files (names starting with .)
ls -lh          # long format with human-readable file sizes
ls -lht         # sort by modification time, newest first
ls /path/to/dir # list a different directory without moving there
```

### `cd`: move around
```bash
cd my_project        # go into a folder called my_project
cd ..                # go up one level
cd ../..             # go up two levels
cd ~                 # go to your home directory
cd                   # same as above
cd -                 # go back to the previous directory
cd /full/path/to/dir # use an absolute path
```

**Absolute vs. relative paths**
- *Absolute* paths start with `/` and work from anywhere (e.g. `/home/your_username/data`).
- *Relative* paths are based on where you currently are (e.g. `data/raw`).

### Common O2 locations

| Path | Purpose |
|------|---------|
| `/home/$USER` | Your home directory (small quota, good for scripts and configs) |
| `/n/scratch/...` | Scratch space for large temporary data (files are deleted after a set period of inactivity) |
| `/n/data1`, `/n/groups`, etc. | Lab/department shared storage (if your group has it) |

> Check the official O2 documentation for current quotas, scratch setup instructions, and purge policies.

---

## Working with Files and Directories

### `mkdir`: make a directory
```bash
mkdir results                  # create one directory
mkdir -p project/data/raw      # create nested directories in one go
```

### `touch`: create an empty file
```bash
touch notes.txt
```

### `cp`: copy
```bash
cp file.txt file_backup.txt       # copy a file
cp file.txt /path/to/destination/ # copy into another directory
cp -r my_folder my_folder_copy    # copy a directory (-r = recursive)
```

### `mv`: move or rename
```bash
mv old_name.txt new_name.txt      # rename
mv file.txt /path/to/destination/ # move
```

### `rm`: delete
```bash
rm file.txt          # delete a file
rm -r old_folder     # delete a folder and everything in it
rm -i file.txt       # ask for confirmation first
```

> **Warning:** There is no trash can on the command line. Deleted files are gone. Double-check before using `rm -r`, and **never** run `rm -rf` unless you are absolutely sure of the path.

### Wildcards
```bash
ls *.txt        # all files ending in .txt
rm temp_*       # all files starting with temp_
cp sample?.fq . # ? matches a single character
```

---

## Viewing File Contents

| Command | What it does |
|---------|--------------|
| `cat file` | Print the whole file to the screen |
| `head file` | Show the first 10 lines (`head -n 20 file` for 20) |
| `tail file` | Show the last 10 lines |
| `tail -f file` | Follow a file as it grows (great for log files; `Ctrl+C` to stop) |
| `less file` | Scroll through a file (`q` to quit, `/word` to search) |
| `wc -l file` | Count the lines in a file |

```bash
head -n 5 samples.csv
tail -f slurm-12345678.out
less big_output.txt
```

---

## Editing Files with nano

`nano` is a simple text editor that runs in the terminal, and it is a good choice if you're new to the command line.

### Open or create a file
```bash
nano my_script.sh
```
If the file doesn't exist, nano will create it when you save.

### Basic workflow
1. Open the file with `nano filename`.
2. Type or edit your text. Use the arrow keys to move around.
3. Press **`Ctrl+O`**, then **`Enter`** to save ("Write Out").
4. Press **`Ctrl+X`** to exit.

If you exit with unsaved changes, nano will ask whether to save. Press `Y` to save, `N` to discard, or `Ctrl+C` to cancel.

### Common shortcuts

In nano, `^` means the `Ctrl` key. The shortcuts are also listed at the bottom of the nano screen.

| Shortcut | Action |
|----------|--------|
| `Ctrl+O` | Save file |
| `Ctrl+X` | Exit |
| `Ctrl+W` | Search for text |
| `Ctrl+\` | Search and replace |
| `Ctrl+K` | Cut the current line |
| `Ctrl+U` | Paste the cut line |
| `Ctrl+A` / `Ctrl+E` | Jump to start / end of line |
| `Ctrl+_` | Go to a specific line number |
| `Alt+U` | Undo |
| `Alt+E` | Redo |
| `Ctrl+G` | Open help |

> **Tip:** Pasting into nano from your clipboard usually works with your terminal's paste shortcut (`Cmd+V` on Mac, `Ctrl+Shift+V` on many Linux/Windows terminals).

---

## Using Software Modules

O2 uses **modules** to manage installed software.

```bash
module avail              # list all available modules
module avail samtools     # search for a specific tool
module load samtools      # load a module (use the specific version if needed)
module list               # show currently loaded modules
module unload samtools    # unload a module
module purge              # unload all modules
```

Some modules have dependencies and must be loaded in a particular order. `module spider <name>` or the O2 documentation can help.

---

## Running Jobs

O2 uses the **Slurm** scheduler. There are two main ways to run work.

### Interactive job
Good for testing, debugging, and short tasks:

```bash
srun --pty -p interactive -t 0-2:00 --mem=4G -c 1 /bin/bash
```

| Flag | Meaning |
|------|---------|
| `-p` | Partition (e.g. `interactive`, `short`, `medium`, `long`) |
| `-t` | Time limit (`D-HH:MM`) |
| `--mem` | Memory requested |
| `-c` | Number of CPU cores |

Type `exit` to end the interactive session.

### Batch job
Good for longer or repeated work. Create a script (e.g. with `nano my_job.sh`):

```bash
#!/bin/bash
#SBATCH -p short               # partition
#SBATCH -t 0-01:00             # time (D-HH:MM)
#SBATCH -c 1                   # number of cores
#SBATCH --mem=4G               # memory
#SBATCH -o %j.out              # standard output file (%j = job ID)
#SBATCH -e %j.err              # standard error file
#SBATCH --mail-type=END,FAIL   # email when job ends or fails
#SBATCH --mail-user=you@example.com

module load samtools

echo "Hello from $(hostname)"
samtools --version
```

Submit it:

```bash
sbatch my_job.sh
# Submitted batch job 12345678
```

---

## Checking on Your Jobs

### `squeue`: see pending and running jobs
```bash
squeue -u $USER                 # all your jobs
squeue -u $USER -t RUNNING      # only running jobs
squeue -u $USER -t PENDING      # only pending jobs
squeue -j 12345678              # a specific job
squeue -u $USER --start         # estimated start times for pending jobs
```

Common job states:

| Code | State | Meaning |
|------|-------|---------|
| `PD` | Pending | Waiting for resources |
| `R` | Running | Job is running |
| `CG` | Completing | Job is finishing up |

### `sacct`: see finished jobs and resource usage
```bash
sacct -j 12345678
sacct -j 12345678 --format=JobID,JobName,Partition,State,Elapsed,ReqMem,MaxRSS,ExitCode
sacct -u $USER -S 2024-01-01    # your jobs since a given date
```

Useful job end states: `COMPLETED`, `FAILED`, `CANCELLED`, `TIMEOUT`, `OUT_OF_MEMORY`.

> Use `sacct` output (`Elapsed`, `MaxRSS`) to tune your future requests for time and memory so you request what you need without over-asking.

### `scontrol`: detailed information about a job
```bash
scontrol show job 12345678
```

### `scancel`: cancel jobs
```bash
scancel 12345678                # cancel one job
scancel -u $USER                # cancel ALL of your jobs (use carefully!)
scancel -u $USER -t PENDING     # cancel only your pending jobs
```

### Checking output while a job runs
```bash
tail -f 12345678.out
```

### Other useful cluster commands
```bash
sinfo                # view partitions and node availability
sinfo -p short       # info for one partition
```

---

## Handy Tips

- **Tab completion:** Start typing a file or folder name and press `Tab` to auto-complete it.
- **Command history:** Press the up arrow to cycle through previous commands, or use `history` to list them.
- **Search history:** Press `Ctrl+R` and start typing to find an earlier command.
- **Stop a running command:** `Ctrl+C`
- **Clear the screen:** `clear` or `Ctrl+L`
- **Get help on a command:** `man <command>` (e.g. `man ls`, with `q` to quit) or `<command> --help`
- **Check disk usage:** `du -sh folder_name` shows the total size of a folder.
- **Transfer files:** Use `scp` or `rsync` from your local machine, or a tool like Globus for large transfers.

```bash
# Copy a file from your computer TO O2 (run this on your local machine)
scp local_file.txt your_username@o2.hms.harvard.edu:/home/your_username/

# Copy a file FROM O2 to your computer (run this on your local machine)
scp your_username@o2.hms.harvard.edu:/home/your_username/results.txt .
```

---

## Further Resources
- O2 documentation on the HMS Research Computing wiki
- Slurm documentation: https://slurm.schedmd.com/documentation.html
- Contact HMS Research Computing for account or cluster issues