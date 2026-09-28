# Setting Up for Transcriptomics on O2

> [←](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/00%20Install%20conda.md) If you don't yet have python (miniconda) installed on O2 [go back a step](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/00%20Install%20conda.md).
> 
> [→](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Trim%20Adapters%20and%20QC.md) If you've already set up your conda environment, proceed to [trimming](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/O2%20Trim%20Adapters%20and%20QC.md).


This step ensures that:
1. You have a scratch directory on O2
2. You have a conda environment called `transcriptomes` that includes all the packages you will need to run the code in this repo.

## Create a Scratch Directory
If you do not already have a scratch folder, you will need to create one. Your scratch folder is located at `/n/scratch/users/<first_hms_id_char>/<HMSID>`, for example: `/n/scratch/users/a/abc123`. 

```bash
#run from a LOGIN NODE to create a scratch directory
/n/cluster/bin/scratch_create_directory.sh

#note the location of your scratch folder and update it in your .sh scripts 
```
Official O2 scratch directory docs [here](https://harvardmed.atlassian.net/wiki/spaces/O2/pages/2652045313/Scratch+Storage). 

## Set-Up
If you don't already have conda installed on O2, start here [O2 Install conda](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/00%20Install%20conda.md)

### Start an Interactive Session
When you are installing programs you should do so in an interactive session, because there is some computation going on:
```bash
#12 hour interactive session
srun --pty -t 0-12:00:00 -p interactive /bin/bash
```

### Environment Setup
You are going to use a .yml file I generated from my `transcriptomes` environment to set up your own conda environment called `transcriptomes`:

First, copy the contents of the transcriptomes_env.yml from GitHub and save it as a new file on O2

```bash
# open the text editor
nano

# paste the file contents

# press ctrl+X to ext - you will be asked whether you want to save

# press y to confirm you want to save changes

# type the filename, then press enter to save
transcriptomes_env.yml
```

Now create the conda environment:
```bash
# deactivate any active envs
conda deactivate

# create your new environment using the .yml file
conda env create -f transcriptomes_env.yml
```

Activate your `transcriptomes` environment to check that everything worked:
```bash
# activate env
conda activate transcriptomes
```