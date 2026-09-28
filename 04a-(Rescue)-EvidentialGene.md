# Running EvidentialGene for the Rescue Assembly Workflow
> [←](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/rescue_assembly/03%20Pre-Normalization%20for%20the%20Rescue%20Assembly.md) If you have not already **pre-normalized your reads**, then [go back a step](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/rescue_assembly/03%20Pre-Normalization%20for%20the%20Rescue%20Assembly.md).
> 
> → If you have already ran EvidentialGene, then the last step is to run the [Rescue Assembly Script](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/rescue_assembly/00%20Rescue%20Assembly.md).

## Running Assemblers for Rescue Assembly Pipeline
Refer to the general [EvidentialGene page](https://github.com/Allard-Lab/slug-transcriptomics/blob/main/04%20EvidentialGene.md) for usage and explanation of the scripts. 

For the Rescue Assembly Pipeline, you must run each assembler for each normalization dataset. Most often this will be four total runs, two BBNorm and two Trinity, both at low and high coverage. Also note, we use the **--no-normalize** flag here because we ran pre-normalization. 

When you run the `launch_parallel_assemblies.sh` you will have to **confirm** the jobs before they are submitted by pressing the 'y' key. Review the information printed in terminal before running the jobs - this is especially important if you are *re-running* any failed jobs, the script should automatically detect any completed jobs and skip them. 

#### Example
```bash
# go to the dir where your to_norm.txt list is stored
cd /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/

# it is the same as the normalization list, so you can simply copy that list
cp to_norm.txt sample_list.txt

# move it to your normalized/ dir
mv sample_list.txt normalized/

# go to the normalized/ dir
cd normalized/

# and then make a copy in each pre-normalization dir
cp sample_list.txt bbnorm30
cp sample_list.txt bbnorm100
cp sample_list.txt trinity_norm30
cp sample_list.txt trinity_norm100

# now, navigate to the pipeline folder to run the assemblers
cd /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/evigene/

# Run full pipeline
bash launch_parallel_assemblies.sh --no-normalize \
-i /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/bbnorm100 \
-o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/bbnorm100/evigene \
-w /n/scratch/users/${USER:0:1}/${USER}

bash launch_parallel_assemblies.sh --no-normalize \
-i /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/bbnorm30 \
-o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/bbnorm30/evigene \
-w /n/scratch/users/${USER:0:1}/${USER}

# ----------------------------------------------------------------------
# Trinity
bash launch_parallel_assemblies.sh --no-normalize \
-i /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/trinity_norm100 \
-o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/trinity_norm100/evigene \
-w /n/scratch/users/${USER:0:1}/${USER}

bash launch_parallel_assemblies.sh --no-normalize \
-i /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/trinity_norm30 \
-o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/trinity_norm30/evigene \
-w /n/scratch/users/${USER:0:1}/${USER}
```

## Running EvidentialGene for the Rescue Assembly
Running EvidentialGene for the Rescue Assembly Pipeline is exactly the same, it just needs to be run separately for each of your (usually four) output folders from the assemblies. 

#### Example
The assemblies, especially Trinity, can take quite a while to finish up.
```bash
cd /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/

#check that all your assemblers have finished
echo "bbnorm100" 
ls bbnorm100/evigene/evigene_input/
echo "bbnorm30" 
ls bbnorm30/evigene/evigene_input/
echo "trinity_norm100" 
ls trinity_norm100/evigene/evigene_input/
echo "trinity_norm30" 
ls trinity_norm30/evigene/evigene_input/
```

If all of your folders have 3x assemblies per sample (or however many assemblers you decided to run) and the same number of total assemblies you're good to go, if not - check whether all your assemblies successfully finished. 

Run EvidentialGene:
```
# bbNorm
sbatch /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/evigene/run_evigene.slurm \
-i /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/bbnorm100/evigene/evigene_input \
-o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/bbnorm100/evigene/output_evigene \
-s Elysia_clarki \
-w /n/scratch/users/${USER:0:1}/${USER}

sbatch /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/evigene/run_evigene.slurm \
-i /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/bbnorm30/evigene/evigene_input \
-o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/bbnorm30/evigene/output_evigene \
-s Elysia_clarki \
-w /n/scratch/users/${USER:0:1}/${USER}

# ----------------------------------------------------------------------
#Trinity
sbatch /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/evigene/run_evigene.slurm \
-i /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/trinity_norm100/evigene/evigene_input \
-o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/trinity_norm100/evigene/output_evigene \
-s Elysia_clarki \
-w /n/scratch/users/${USER:0:1}/${USER}

sbatch /n/data1/hms/cellbio/allard/lab/pipelines/txm_assembly/evigene/run_evigene.slurm \
-i /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/trinity_norm30/evigene/evigene_input \
-o /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/normalized/trinity_norm30/evigene/output_evigene \
-s Elysia_clarki \
-w /n/scratch/users/${USER:0:1}/${USER}
```