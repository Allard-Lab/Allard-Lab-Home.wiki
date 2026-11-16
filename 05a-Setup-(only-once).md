## 1. Create the `annot` conda environment

Build it on a compute node (solving on a login node is slow and can get killed):
```bash
srun -p interactive -c 4 --mem=16G -t 2:00:00 --pty bash
conda activate            # reset to base
conda env create -f /n/data1/hms/cellbio/allard/lab/utils/annot_env.yml
conda activate annot
bash /n/data1/hms/cellbio/allard/lab/utils/check_annot_env.sh
```
Every line should say `[ OK ]` and the last line `RESULT: all checks passed`. Warnings about `signalp` / `deeptmhmm` are expected until you finish section 2.

Notes:
- **Do not install TransDecoder or InterProScan into this environment.** The pipeline uses the shared copies in `/n/data1/hms/cellbio/allard/lab/programs/`.
- **DIAMOND must be 2.2.8 or newer.** Versions 2.1.x silently drop most of their output on large inputs, with no error. The check script tests this.
- The pipeline activates an environment named exactly `annot`. Do not rename it.

### If you already have an older `annot` environment
Environments built before the DIAMOND 2.2.8 update must be rebuilt. Make sure none of your annotation jobs are running (`squeue -u $USER`), then:
```bash
conda activate
conda rename -n annot annot_old
conda env create -f /n/data1/hms/cellbio/allard/lab/utils/annot_env.yml
conda activate annot
bash /n/data1/hms/cellbio/allard/lab/utils/check_annot_env.sh
```
Once your next run completes, remove the old one with `conda env remove -n annot_old`.

## 2. Set up DeepTMHMM and SignalP
### DeepTMHMM
These two programs require manual installation where each program is installed in exactly the right order to set up the conda environments correctly.

> [!TIP]
> Although this is one code block, it is best to run it line by line
```bash
# navigate to the DeepTMHMM Dir
cd /n/data1/hms/cellbio/allard/lab/programs/DeepTMHMM-Academic-License-v1.0

# reset conda to base env
conda activate

# create an empty deeptmhmm conda env with python 3.8
mamba create -n deeptmhmm python=3.8 -y
conda activate deeptmhmm

mamba install -c conda-forge hdf5 -y

pip install wheel Cython==0.29.37 pkgconfig==1.5.5

pip install torch==1.5.0+cpu torchvision==0.6.0+cpu -f https://download.pytorch.org/whl/torch_stable.html

grep -v "torch" requirements.txt > /tmp/requirements_no_torch.txt
pip install -r /tmp/requirements_no_torch.txt
```

Test with:
```
mkdir -p /tmp/deeptmhmm_test
echo -e ">test\nMKLVQSLLFLLLASSAVAGADQTGTAGVDTQAA" > /tmp/deeptmhmm_test/test.faa
python predict.py --fasta /tmp/deeptmhmm_test/test.faa --output-dir /tmp/deeptmhmm_test/out
ls -lh /tmp/deeptmhmm_test/out/
```

### SignalP
> [!TIP]
> Although this is one code block, it is best to run it line by line
```bash
# reset conda to base env
conda activate

# create an empty signalp conda env with python 3.9
conda create -n signalp python=3.9 -y
conda activate signalp

conda install "numpy<2.0" "mkl<2024.1" -y
conda install pytorch torchvision cpuonly "mkl<2024.1" -c pytorch -y

cd /n/data1/hms/cellbio/allard/lab/programs/signalp6_fast/signalp-6-package

grep -v -E "torch|numpy" requirements.txt > /tmp/requirements_no_torch_numpy.txt
pip install -r /tmp/requirements_no_torch_numpy.txt

cp -r /n/data1/hms/cellbio/allard/lab/programs/signalp6_fast/signalp-6-package /tmp/signalp-6-package-build
cd /tmp/signalp-6-package-build
pip install --no-deps .

CONDA_SP=$(python -c "import site; print(site.getsitepackages()[0])")
mkdir -p "${CONDA_SP}/signalp/model_weights/"
cp models/distilled_model_signalp6.pt "${CONDA_SP}/signalp/model_weights/"
```

Test with:
```
mkdir -p /tmp/signalp_test
echo -e ">test\nMKLVQSLLFLLLASSAVA" > /tmp/signalp_test/test.faa
signalp6 --fastafile /tmp/signalp_test/test.faa --organism eukarya --output_dir /tmp/signalp_test/out --mode fast --format txt
cat /tmp/signalp_test/out/prediction_results.txt

cd ~
rm -rf /tmp/signalp-6-package-build /tmp/signalp_test /tmp/requirements_no_torch_numpy.txt
```

Afterwards, re-run `bash /n/data1/hms/cellbio/allard/lab/utils/check_annot_env.sh` inside `annot`; the warnings should be gone.