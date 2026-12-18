> [[←|00a Install conda (only once)]] If you don't yet have python (miniconda) installed on O2 [[go back a step|00a Install conda (only once)]].
> 
> [[→|02 Trim Adapters & QC]] If you've already set up your conda environment, proceed to [[trimming|02 Trim Adapters & QC]].

## Set-Up
If you don't already have conda installed on O2, start here: [[00a Install conda (only once)]]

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
