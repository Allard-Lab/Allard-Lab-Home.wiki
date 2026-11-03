> [[←|00 Install conda]] If you don't yet have python (miniconda) installed on O2 [[go back a step|00 Install conda]].
> 
> [[→|02 Trim Adapters & QC]] If you've already set up your conda environment, proceed to [[trimming|02 Trim Adapters & QC]].


This step ensures that:
1. You have a scratch directory on O2
2. You have a conda environment called `transcriptomes` that includes all the packages you will need to run the code in this repo.

## Create a Scratch Directory
If you do not already have a scratch folder, you will need to create one. Your scratch folder is located at `/n/scratch/users/<first_hms_id_char>/<HMSID>`, for example: `/n/scratch/users/a/abc123`. 

To create your scratch folder:
```bash
#run from a LOGIN NODE to create a scratch directory
/n/cluster/bin/scratch_create_directory.sh

#note the location of your scratch folder and update it in your .sh scripts 
```
Official O2 scratch directory docs [here](https://harvardmed.atlassian.net/wiki/spaces/O2/pages/2652045313/Scratch+Storage). 

## Set-Up
If you don't already have conda installed on O2, start here: [[00 Install conda]]

### Start an Interactive Session
When you are installing programs you should do so in an interactive session, because there is some computation going on:
```bash
#12 hour interactive session
srun --pty -t 0-12:00:00 -p interactive /bin/bash
```

### Environment Setup
You are going to use a .yml file I generated from my `transcriptomes` environment to set up your own conda environment called `transcriptomes`:

First, locate the shared .yml file for the transcriptomes env, located at `/n/data1/hms/cellbio/allard/lab/utils`

```bash
# navigate to dir
cd /n/data1/hms/cellbio/allard/lab/utils

# look at contents
ls
```

this *should* be the most updated .yml file. You can also copy and paste the file from [here](https://github.com/Allard-Lab/Allard-Lab-Home/blob/main/utils/transcriptomes_env.yml).

Now create the conda environment:
```bash
# deactivate any active envs (this will return you to the "base" environment)
conda activate

# create your new environment using the .yml file
conda env create -f transcriptomes_env.yml
```

Activate your `transcriptomes` environment to check that everything worked:
```bash
# activate env
conda activate transcriptomes
```
When you activate a new conda environment, you should see the name in parentheses at the beginning of your command prompt change to your environment name:

![](https://github.com/Allard-Lab/Allard-Lab-Home/blob/main/images/env_example.png)
