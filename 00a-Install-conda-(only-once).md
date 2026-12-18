> [[→|01 Transcriptomics Env Setup]] If you already have conda installed, proceed to [[environment setup|01 Transcriptomics Env Setup]].
> 

## Installing `conda`, an environment and package manager

### Start an Interactive Session
When you are installing programs you should do so in an interactive session, because there is some computation going on:
```bash
#12 hour interactive session
srun --pty -t 0-12:00:00 -p interactive /bin/bash
```

### Clean Installation
This tutorial will install `miniconda` for your O2 account

Fetch the latest version of `miniconda`
```bash
#install the latest 64-bit version
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```

Install in batch mode
```bash
# install in batch mode
bash Miniconda3-latest-Linux-x86_64.sh -b 
```

Add conda to your path:
```bash
# update path
~/miniconda3/condabin/conda init

#re-load your bash for changes to take effect
source ~/.bashrc
```

## Installing Packages from channels
Channels are a collection of recipes, build infrastructure, and distributions for python packages. There are many different channels, but Conda-forge is the most extensive and tends to be kept up-to-date. It is a good idea to install packages from the same channel as much as possible to help reduce conflicts. You can choose to set your default channels with the following code: 
```bash
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
conda config --show channels channel_priority
```

Now, when you use the `conda` command to install, it will automatically install from conda-forge first, e.g.:
`conda install shadie`

### Use `mamba`, a better solver for conda

You can install packages with the typical `conda install` command. However, a newer solver has been written for conda using C++, which tends to be much faster than the original `conda` solver. If you create a new environment with the `mamba` command then your new environment will automatically have mamba available. If you use the old `conda create` command, then you will need to run `conda install mamba` before you can use the `mamba` solver.

Install mamba in your base environment (only once)
```bash
# deactivate and active conda envs and return to base
conda activate

#install the mamba solver
conda install mamba
```

Example of how to make an environment with mamba
```bash
# create a new environment with mamba:
mamba create -n myenv

conda activate myenv

#then mamba is already available to you
mamba install numpy

# --------
# if you created an env with the conda command
conda create -n oldenv

# then you just need to activate it and install mamba 
conda activate oldenv

conda install mamba

mamba install numpy

```


## Create a Working Environment
I personally like to create a new environment for every "task" that I am going to do on O2. In the next step we will create an environment specific to de novo transcriptome assembly. You may take another approach, for example some people create a different environment for every Python version:

```bash
#This code creates the environment
conda create -n py38 python=3.8

#This code sets the working environment
conda activate py38
```
Note, this code creates a Python 3.8 environment, which is not the latest version of Python. 