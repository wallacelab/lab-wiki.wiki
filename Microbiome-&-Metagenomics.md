---

## Microbiome & Metagenomics

### Kraken2
- Classifies sequences into likely taxa using **k-mer–based matching**.
- **Pro tip:** Loading the database can take a long time. If running many analyses, it can be much faster to copy the database to `/dev/shm` (a virtual RAM disk, i.e., preloading it into memory) and use the `--memory-mapping` option.

---

### DADA2
- Denoises and infers exact **amplicon sequence variants (ASVs)** from 16S/ITS reads using a **model-based approach**.

#### Installation with conda
Create a dedicated conda environment with a compatible R/Bioconductor stack and Jupyter support:

```bash
conda create -n r_dada2_jupyter \
  python=3.11 \
  r-base=4.3.3 \
  bioconductor-dada2 \
  notebook \
  r-irkernel \
  -c conda-forge -c bioconda \
  --strict-channel-priority
```
##### Environment activation
```
conda activate r_dada2_jupyter
```

##### Register R as a Jupyter kernel
```
R -e "IRkernel::installspec(name='r_dada2_jupyter', displayname='R (DADA2 conda)')"
```

##### Launch Jupyter Notebook
```
jupyter notebook
```

## DESeq2

Used for differential abundance analysis in microbiome studies or differential expression analysis in RNA-seq.

Recommended resource:
https://www.atakanekiz.com/technical/a-guide-to-designs-and-contrasts-in-DESeq2/

A clear guide to setting up designs and contrasts in DESeq2. This is highly recommended, as contrasts can be tricky to define correctly. Pay special attention to the “two factors with interaction” section, which is a common experimental scenario. Using the contraster() function (instead of shorthand contrast specifications) is recommended, as it makes comparisons more explicit and easier to interpret.



