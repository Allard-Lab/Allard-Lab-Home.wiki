## Interpreting Your MultiQC Results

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
![](
![](https://github.com/Allard-Lab/Transcriptomics-Docs/blob/main/images/fastqc_overrepresented_sequences_plot.png)
)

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

### Overrepresented Sequences
When we design RNA-seq experiments, even using bulk approaches, we are often trying to target a specific cell population. This means the overrepresentation is actually *the goal*. Take a look at my plot:

![](../images/fastqc_overrepresented_sequences_plot.png)
![](../../images/fastqc_overrepresented_sequences_plot.png)
![](Transcriptomics-Docs/blob/main/images/fastqc_overrepresented_sequences_plot.png)
![](main/images/fastqc_overrepresented_sequences_plot.png)
![](https://github.com/Allard-Lab/Transcriptomics-Docs/blob/main/images/fastqc_overrepresented_sequences_plot.png)

What I see here is consistent patterns *within sample types* - In my 1-3month starve samples I have way more overrepresented sequences and in my seven-day starve (which is probably not that significant of a starve) has consistently lower overrepresentation. We expect overrepresentation in this dataset in general because of the presence of plastid cells, which are full of chloroplasts. The chloroplasts are going to skew the data strangely, so the presence of overrepresented sequences is not strange. 
