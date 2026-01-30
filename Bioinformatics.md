# Bioinformatics

## QUANTITATIVE GENETICS (Specifically QTL & GWAS Analyses)
These analyses are intended to identify regions of the genome that are associated with a particular phenotype. To run these types of analyses you need to have genotype data for a population and the corresponding genotype data for that population. Usually, genotype data comes in a variant call format file (*.vcf) or a HapMap file (*.hmp). Occasionally though you may receive raw reads that you have to convert to genotypes. The phenotype files are almost invariably simple csv files. Filtering and preparation of genotypes/phenotypes and a simple QTL analysis. Be aware that 90% of the work for these types of analyses is doing quality control and filtering on your data.

### TOOLS
**Tassel:** This is a GUI-based program that contains all the tools required to conduct a GWAS or QTL study and is a great place to start is you have a vcf/hmp file and haven’t done one of these analyses before or if you have limited command line experience. There are some quirks and there is a bit of a learning curve but it is a great place to start. (https://www.maizegenetics.net/tassel)

**Cutadapt:** This is a relatively harsh read trimming program. It works well but I find the default parameters to be stringent, which can result in the loss of good data. It’s a good program but check your results with FastQC. (https://cutadapt.readthedocs.io/en/stable/guide.html)

**Trimmomatic:** This is an alternative read trimming program. It works well but it can be a little clunky to run. It’s a good alternative to Cutadapt but again, check your results with FastQC.

**FastQC:** This is a critical tool used to do quality checks on your reads. It quantifies all kinds of metrics on your reads including things like read length, GC content, and adapter content which are useful to evaluate how well your initial read processing was conducted.

**multiQC:** If you have a ton of fastq files that you want to do quality control on you can use multiQC which is essentially a wrapper for FastQC that can accommodate large numbers of FastQC outputs and parse them into something meaningful.

**Bowtie/Bowtie2:** This is a read mapping program used to take sequence reads and align them to a reference genome. As such a requirement of this tool is a fasta file containing the genome which you can download from any number of online repositories such as NCBI, Gramene, or Phytozome. Bowtie and Bowtie2 are older programs but I find they work quite well and reliably for everyday short-read mapping. They are also widely used in the literature though many other mappers exist that may be more appropriate for your reads (for example, minimap2 which is used for long read PacBio/Nanopore reads).

**BWA:** Another simple short read mapper that is commonly used in the literature. It is also an older read alignment program but again it is relatively fast and reliable. It is a good alternative to Bowtie/Bowtie2.

[**HTSlib:**](https://www.htslib.org/doc/)
**SAMtools:** This suite of tools contains various useful functions for the manipulation of sam/bam files which are the output of read mappers like Bowtie and Bwa. It is used to sort and index your bam files which will allow you to visualize them in something like IGV or Geneious (see the comparative genomics section for details on these programs).

**BCFtools:** BCFtools specifically the BCFtools Call function is used to convert the sorted, indexed bam files from samtools into a VCF format SNP file you can use in downstream analyses. The parameters you use are heavily dependent on your system so I recommend reading the manual to make your choices.

**GATK:** tools for analyzing high-throughput sequencing data with a primary focus on variant discovery. Here is a practical GATK joint genotyping pipeline using GenomicsDBImport and GenotypeGVCFs

1. generate per-sample GVCFs

```gatk HaplotypeCaller \
    -R /path/to/reference.fa \
    -I sample.bam \
    -O sample.g.vcf.gz \
    -ERC GVCF
```
2. Import GVCFs into GenomicsDB ** always import all GVCFs into one GenomicsDB per interval to avoid batch effects **

```gatk GenomicsDBImport \
    --genomicsdb-workspace-path db_LG1 \
    --sample-name-map sample_map.txt \
    --reader-threads 5
```
where the sample_map.txt.is tab-delimited
sample1   /path/to/sample1.g.vcf.gz
sample2   /path/to/sample2.g.vcf.gz
...

3. Joint genotyping with GenotypeGVCFs

```gatk GenotypeGVCFs \
    -R /path/to/reference.fa \
    -V gendb://db_LG1 \
    -O LG1.vcf.gz
```
4. Concatenate all LGs into genome-wide VCF

```bcftools concat -Oz -o all_samples.vcf.gz \
    combined_LG1.vcf.gz combined_LG2.vcf.gz ... combined_LGn.vcf.gz
bcftools index all_samples.vcf.gz
```
Tips: you can also create interval list for speed and memory efficiency
LG1:1-10000000
LG1:10000001-20000000
LG1:20000001-30000000 ** check chromosome lengths to avoid invalid intervals **

```gatk GenomicsDBImport \
    --genomicsdb-workspace-path db_LG1_chunk1 \
    --intervals LG1:1-10000000 \
    --sample-name-map sample_map.txt \
    --reader-threads 5

   gatk GenotypeGVCFs \
    -R /path/to/reference.fa \
    -V gendb://db_LG1_chunk1 \
    -O LG1_chunk1.vcf.gz

bcftools concat -Oz -o combined_LG1.vcf.gz \
    LG1_chunk1.vcf.gz LG1_chunk2.vcf.gz LG1_chunk3.vcf.gz
bcftools index combined_LG1.vcf.gz
```

[**R:**](https://www.r-project.org/) This will be used to visualize and evaluate your phenotypes and genotype data. And can serve as the backbone of your analysis. There are tons of packages available in R that can be used to filter and evaluate genomic and phenotypic data.
* **lme4:** Contains functions for modeling data using linear regression. Useful to generate BLUPS for your phenotype data.
* **rQTL2:** A series of functions for running QTL analyses. It has some annoyingly specific file input requirements which are outlined in the manual. However, once these files are assembled and formatted correctly it is extremely simple to identify QTL.
* **ggplot2:** Use this to visualize literally anything and everything. Learn it and it will serve you well (see data carpentry module “Data Analysis and Visualisation in R for Ecologists”). You can use generative AI to help you fine-tune things on the plots. [GGPLOT2 Basics](https://datacarpentry.github.io/R-ecology-lesson/instructor/04-visualization-ggplot2.html) - Data Carpentry lesson introducing GGPLOT2.

### Notes on Best Practices:

1. You will spend most of your time on these analyses doing quality control and filtering. This is normal and should be expected. QTL and GWAS analyses are dependent on well-filtered, clean data. And as you likely know there is no such thing as “clean” raw data.

2. Import phenotype data into R and plot each phenotype as a scatter and a histogram. This seems trivial but it is actually CRITICAL. You want to look for strange patterns in the scatter that would indicate data entry issues or data duplication. Also, check the histograms to see if the data are generally normally distributed. These simple things give you a feel for the data and the general range of phenotype values. It will also help you identify and remove obvious outliers.

3. Look for patterns. Your beautiful brain is REALLY good at spotting patterns in data. Patterns can be good or bad depending on your data but bottom line if you observe a pattern, figure out WHY you’re observing the pattern. That is the only way to know how to proceed with the analysis.

4. Use an R notebook or similar markdown when doing these analyses. It is a convenient way to share analyses and make them interpretable and reproducible. People in the lab have used GitHub for this. I have used R markdown. It’s really up to you which you choose but use something with markdown so you can make clean, sharable, and reproducible reports for us and our collaborators.

5. Check the minor allele frequency. This is a useful quality control check for your genotypes to ensure that the population is behaving as expected. For example, a BC1S3 population in maize should have a MAF of ~0.25. However, its a major red flag if your supposed BC1S3 pop has an estimated MAF of 0.5. It’s a simple quality control check but gives you confidence in the quality of your data.

6. Run PCAs on your genotypes. This is yet another simple quality control measure you can employ to evaluate whether or not your genotypes can be trusted. The PCA can be run in R or Tassel and is a means by which you can cluster your data. Essentially the closer two points are in a PCA the more similar they are. It is an effective means to look for relationships between your genotypes. Again, you are looking for outstanding patterns. Are there sub-clusters? Do the sub-clusters make sense with how the population was made? If not, you may have genetic contamination in your population and need to toss out some individuals. 

7. Visually inspect your data. This cannot be stressed enough LOOK AT YOUR DATA. It is very easy to just roll through each step of an analysis and assume everything worked correctly but it is vital to your success to investigate the data at each step to ensure things are operating as you expect. 

## COMPARATIVE GENOMICS (Comparisons Between Genomes)

These types of analyses are useful for evaluating the relationships between genomes both within the same species and in different species. When looking at crops, wild ancestors are often sequenced and compared to modern genotypes to identify changes related to crop domestication. From the perspective of basic science, these analyses can be used to evaluate evolutionary changes/relatedness and can provide context into the evolutionary and genetic history of an organism(s). From a practical perspective, these studies can give insight into the mechanism and genetic changes that take place during domestication.

### TOOLS

**Geneious:** This is the “Do Everything” program of bioinformatics which is its greatest strength and biggest weakness. It can essentially do every analysis but it’s a beast to learn. It excels at annotation which is critical for comparing genomes. However, it is limited by the power of your local machine. You can probably connect it to the HPC but I don’t know how. It requires a paid subscription, but UGA has an enterprise version of the software you can use for free with no restrictions. There is a learning curve but it can be really useful, especially if you want to organize everything in one place. It’s also useful in the wet lab for designing primers or annotating/designing constructs.

**IGV:** Short for Integrated Genomics Viewer. This tool is used to visualize indexed sorted bam files and annotation files (specifically gff3 files). This program is awkward but lets you easily visualize SNPs and coverage of alignment files overlaid onto an annotated genome. I often use this for quality control checks for alignments generated with Bowtie/Bowtie2, and bwa. This can also be valuable when trying to look at the positions of SNPs within genes or evaluating haplotypes for a particular gene among multiple datasets. You can also use it to help identify small structural variations such as small (<10kb) insertions, deletions and/or transposable elements.

**NCBI CDD:** The conserved domain database is a useful tool for investigating functional regions of genes or retrotransposons. It’s as simple as copying your sequence to the text box and hitting run. It provides a visualization of functional domains in the sequence, their reading frame, and orientation.

**BLAST:** This is a powerhouse tool for comparative genomics. It is a quick means to identify the positions of similar DNA sequences on a physical map. The tool is available as a web app and as a command-line application. I strongly urge you to use the command line application. It will produce a tabular output with the coordinates of all the similar sequences to the query in the subject genome with the “best” hit listed first. You can create Python scripts to parse this output to do things like identify orthologs and paralogs, find duplications, search for gene families, identify TE’s and a host of other things. 

**Mauve:** This is an alignment program with both GUI and command line interfaces. The command line is VERY clunky to use but gives you much more control over the alignment parameters so I prefer it. This program was originally designed to align whole bacterial genomes but it works surprisingly well to align large segments of DNA (up to ~200kb). I have used this tool to align 26 whole maize genomes. The key is to make sure both ends of the sequences you want to align share an “anchor” gene and ensure there is no gap extension penalty (this allows for large insertions and deletions caused by TE insertions). You can write a Python script to stitch the subalignments together to make truly massive whole genome alignments efficiently this way. I also used this method to compare whole centromeres at the nucleotide level!

**NCBI:** While this is a data repository rather than a program it is still a “tool” per se and worthy to list. There is a mind boggling amount of free data available to help you supplement your analyses if you look for it. NCBI is a wonderful resource to find genomic, transcriptomic, epigenetic, proteomic, and SNP data on all manner of organisms. I urge you to investigate what is available for your system and think about what you can use to supplement or improve your analyses. Just be sure to take not of what you used (i.e. specific accession numbers) so you can credit the original study that produced the data. There are also tons of databases that you can investigate to answer all kinds of biological questions. I encourage you to peruse what’s available at your leisure.

**MUSCLE:** This is another alignment program but MUSCLE excels at aligning two or more shorter lengths of DNA (<10kb). The command line interface and parameters are easy to use and interpret. It’s also quick and reliable making it a solid aligner for everyday use. You can use this to do nucleotide level comparisons over short DNA lengths.
**MAFFT:** If you need to align THOUSANDS of short (<10kb) sequences (such as 16S sequences) it’s usually better to use MAFFT which is way more efficient at the cost of slightly reduced alignment accuracy. The command line interface and parameters are easy to set up but I only use this when MUSCLE is ineffective.

**Python:** Because most of what you are working with will be text-based tab-delimited files I recommend using Python as your core scripting language. It’s highly flexible and widely used in both industry and academia and has a ton of packages that you can use to work with all kinds of bioinformatics data. It also integrates fairly well with Bash and R.

### Notes on Best Practices:
1. The key to good comparative genomics is coordinates and context, specifically the nucleotide coordinates to the base and the genome that the coordinates come from (the context). Attention to detail is everything.

2. Check your alignments. Looking at the alignments you make in either MEGA or Geneious is necessary to ensure that things are in fact aligned. Aligners will run and provide and output even if two sequences share no similarity but the resulting alignment will be garbage. You MUST LOOK as the alignments to ensure that 

3. Check your orientations. If you’re trying to align two sequences that should align (i.e. gene paralogs) and they are producing a poor alignment, check the orientation of your sequences. It’s possible some are forward and some are reverse which will result in a garbage alignment.

4. Comparative genomics can be tedious. Sometimes the work is just a slog especially if you have to inspect different regions of an annotated genome for epigenetic, transcriptomic and variant data over a bunch of genes and make interpretations on that data. If you can make a script to do something MAKE THE SCRIPT. It is far more reproducible which makes up for any extra time you take developing it.

5. Regularly check on available data. Many comparative genomics projects use publicly available data which is periodically released to repositories like NCBI and Gramene. Regularly check on these repos to see if there are new datasets that you can add to your analyses. 

6. Annotation is a very powerful tool. Most genomes come with annotations but you can add your own annotations to sequences with tools like Geneious. This is EXTREMELY useful for comparing sequences. When generating alignments or looking for specific features in a genome, create annotations for those features. They will greatly simplify your interpretation of the comparisons.