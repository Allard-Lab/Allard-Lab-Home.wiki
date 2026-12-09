## Interpreting Your MultiQC Results

### Copy the MultiQC HTML file to your local computer
You can use FileZilla to copy the MultiQC Report (`multiqc_report.html`) to your local computer in order to view it. 


If you would prefer to copy the file using the terminal, you can use the following approach:
```
#cd into your working directory

#make sure the .html file was created
ls -lh multiqc_report.html

#run this for the filepath and copy the output
pwd
```

In a **new terminal window** that is **local to your computer** run the following command:
```bash
# replace the brackets {} with your relevant info
rsync -avz {YOUR_USERNAME}@o2.hms.harvard.edu:{PWD}/multiqc_report.html {LOCAL_DESTINATION}

#e.g. this is what mine looks like, which will save the file in my downloads folder (mac):
rsync -avz els8255@o2.hms.harvard.edu:/n/data1/hms/cellbio/allard/lab/elissa/2025Dec_eclarki_rnaseq/00_fastq/trimmed/multiqc_report.html ~/Downloads/

# you can use scp if you prefer
scp {YOUR_USERNAME}@o2.hms.harvard.edu:{PWD}/multiqc_report.html {LOCAL_DESTINATION}
```
_Fun Trick_: if you drag and drop a folder from your computer into the terminal window, it will fill in the path to that location. So you just need to add a space after .html and then drag and drop to finish the command


### ✅ **IMPORTANT**

- **Per base/sequence quality scores** - Want consistent, high quality (≥Q30)
- **Adapter content** - Should be minimal (especially if pre-trimmed)
- **GC content distribution** - Check for unusual biases
- **Mapping rates** - % of reads aligning to reference genome
- **Overrepresented sequences** - _This is where your chloroplast transcripts may appear_ (see below)

### ❌ **Not Relevant for RNA-seq**

- **Sequence duplication levels** - High duplication is normal and expected in RNA-seq:
    - Highly expressed genes naturally have many identical reads
    - This isn't a quality issue (unlike in whole-genome sequencing)
    - This is biological, not technical artifact
- **N content** - Rarely an issue with modern sequencers

### Common False Flags in `MultiQC`
- Sequence Length Distribution
- GC Content
- Overrepresented Sequences

### Sequence Length Distribution
Will be falsely flagged by MultiQC, especially in mixed data (here I have a starve time course in *Elysia* + *Bryopsis*)

![](https://github.com/Allard-Lab/Allard-Lab-Home/blob/main/images/fastqc_sequence_length_distribution_plot.png)

Your data is fine if:
- ✅ Consistent across all samples
- ✅ Tight peak indicates clean library
- ✅ Minimal short reads (no degradation signal)
- ✅ Expected length for typical RNA-seq

### GC Content
Same story, I have mixed slug and algae samples here and I see two distinct patterns in my GC content data. I double-checked that one pattern is consistently slug and one pattern is consistently algae. 
- All the samples peaking around 30% are slug
- All the other samples are algae
- This checks out - if this WASN'T the case, that would be cause for concern

![](https://github.com/Allard-Lab/Allard-Lab-Home/blob/main/images/fastqc_per_sequence_gc_content_plot.png)


### Overrepresented Sequences
When we design RNA-seq experiments, even using bulk approaches, we are often trying to target a specific cell population. This means the overrepresentation is actually *the goal*. Take a look at my plot:

![](https://github.com/Allard-Lab/Transcriptomics-Docs/blob/d3f21241f5c81de38fbffd03eb160c56d5b9993b/images/fastqc_overrepresented_sequences_plot.png)

What I see here is consistent patterns *within sample types* - In my 1-3month starve samples I have way more overrepresented sequences and in my seven-day starve (which is probably not that significant of a starve) has consistently lower overrepresentation. We expect overrepresentation in this dataset in general because of the presence of plastid cells, which are full of chloroplasts. The chloroplasts are going to skew the data strangely, so the presence of overrepresented sequences is not strange. 


