# Setting up the EvidentialGene Environment
> [[←|Running EvidentialGene]] Back to running the assemblers and EvidentialGene.

The assembly scripts need a conda environment named **`evigene`** that contains the assemblers (Trinity, rnaSPAdes, RNA-Bloom) and the tools EvidentialGene relies on. You only need to build it **once**.

## 1. Create the `evigene` conda environment

Build it on a compute node (solving on a login node is slow and can get killed):
```bash
srun -p interactive -c 4 --mem=16G -t 2:00:00 --pty bash
conda activate            # reset to base
conda env create -f /n/data1/hms/cellbio/allard/lab/utils/evigene_env.yml
conda activate evigene
bash /n/data1/hms/cellbio/allard/lab/utils/check_evigene_env.sh
```

This takes a while because Trinity and SPAdes pull in many dependencies. If the check ends with `All required tools found.`, you're done and can go back to [[Running EvidentialGene]].

## 2. If something goes wrong

- **`prefix already exists`**: you already have an `evigene` environment. Remove it and rebuild:
  ```bash
  conda env remove -n evigene
  conda env create -f /n/data1/hms/cellbio/allard/lab/utils/evigene_env.yml
  ```
- **`command not found` in a job log** (e.g. `Trinity`, `rnabloom`): run the check script again with the environment active (`conda activate evigene`, then `bash /n/data1/hms/cellbio/allard/lab/utils/check_evigene_env.sh`). Any line that says `MISSING` tells you what's broken.