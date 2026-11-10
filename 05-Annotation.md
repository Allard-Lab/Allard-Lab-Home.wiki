# Annotating Your Transcriptome on O2
Before you start, you need have set up your `annot` conda env. Instructions here:

You only need to setup the annot environment once!

## 1. Config file
Copy the template and edit it for your project:
```bash
cp /n/data1/hms/cellbio/allard/lab/pipelines/annotation/annot_config_TEMPLATE.sh annot_config.sh
nano annot_config.sh
```
The template is the single source of truth and is commented throughout. For your first run, leave all the memory overrides at the end of the file blank and see whether the defaults are enough.

## 2. Run the annotation
```bash
cd <your project directory>
bash /n/data1/hms/cellbio/allard/lab/pipelines/annotation/run_annotation.sh annot_config.sh
```
Full example:
```bash
cd /n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/elysia/rrna_assess/rrna_removed/rescue_assembly/final_assembly/annotation
bash /n/data1/hms/cellbio/allard/lab/pipelines/annotation/run_annotation.sh annot_config.sh
```
If a step fails, the failure email gives the exact command to resume.

## Troubleshooting
- **`Invalid character in sequence: '.'` in a DIAMOND log:** your protein FASTA contains `.` characters. Replace them with `X` in the sequence lines, then re-run from the DIAMOND steps. Pre-made chunk files from an earlier run must be rebuilt too.
- **DIAMOND errors about the version, or very few hits:** run `bash /n/data1/hms/cellbio/allard/lab/utils/check_annot_env.sh` inside `annot`.
