## Microbiome & Metagenomics
* Kraken2 - Classify sequences as belonging to likely species based off of k-mers
  * Pro tip: Loading the database can take a long time. If doing a lot of different runs, it can be much faster to copy your database to /dev/shm (a virtual RAM disk; basically preloading it) and use the --memory-mapping option.

* Dada2 - Denoise and infer exact amplicon sequence variants (ASVs) from 16S/ITS reads using a model-based approach  
  * Install with conda:
`conda create -n r_dada2_jupyter \`
  `python=3.11 \`
  `r-base=4.3.3 \`
  `bioconductor-dada2 \`
  `notebook \`
  `r-irkernel \`
  `-c conda-forge -c bioconda \`
  `--strict-channel-priority`



* DESeq2 - USed for comparing differential abundance in microbiome or differential expression in RNAse
    - https://www.atakanekiz.com/technical/a-guide-to-designs-and-contrasts-in-DESeq2/ - A guide to making contrasts. This is HIGHLY recommended, as it's tricky to do. Especially check the "two factors with interaction" section, as that's a common situation. It's recommended to us the "contraster()" function to set up contrasts (instead of text shorthands) because it's much more obvious and readable what comparison you're making.
