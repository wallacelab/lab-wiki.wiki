# Computational / Bioinformatics Resources

## Table of Contents
  * [General](#General)
  * [Data Management](#Data-Management)
    * [Data Transfer](#Data-Transfer)
    * [Naming Files](#Naming-Files)
  * [Git and Version Control](#Git-and-Version-Control)
  * [Statistics](#Statistics)
  * [Unix/Bash](#Unix/Bash)
  * [R](#R)
  * [Python](#Python)
  * [LaTeX](#LaTeX)
  * [Workflow Languages](#Workflow-Languages)
    * [Reviews](#Reviews)
    * [Snakemake](#Snakemake)
  * [Machine Learning](#Machine-Learning)
  * [Data Visualization](#Data-Visualization)
  * [Reproducible Research](#Reproducible-Research)
  * [High Performance Computing (Sapelo2)](#High-Performance-Computing-(Sapelo2))


***


# General

- [Best Practices for Scientific Computing](https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.1001745), _Wilson et al._ (2017)
- [Good enough practices in scientific computing](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005510), _Wilson et al._ (2017)
- [A Quick Guide to Organizing Computational Biology Projects](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1000424), _Noble WS_ (2009)


***

# Data Management

Below is the rules, principles for organizing and managing datasets.

- [Tidy Data](https://vita.had.co.nz/papers/tidy-data.pdf) by _Hadley Wickham_ - To structure datasets in a way that minimize the time spent 
cleaning.
- [Ten Simple Rules for Creating a Good Data Management Plan](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004525), _Michener WK_ (2015)
- [Data Management Planning](https://data.research.cornell.edu/content/data-management-planning) by Cornell.
- [The FAIR Guiding Principles for scientific data management and stewardship](https://www.nature.com/articles/sdata201618)
- [Data Management](https://www.youtube.com/watch?v=3MEJ38BO6Mo) - The Software Carpentry lecture on data management.
- [Developing a modern data workflow for evolving data](https://www.biorxiv.org/content/10.1101/344804v2), _Yenni et al._ (2018)

## Data Transfer

Sources for transferring large data securely.

- [SendFiles](https://sendfiles.uga.edu) - UGA source for securely sharing sensitive documents and large files online.
- [UGA Google Drive](https://eits.uga.edu/hardware_and_software/software/g_suite_at_uga/) - UGA offers eligible students, faculty and staff access to several Google collaborative tools within the uga.edu domain.
- The File Transfer nodes (xfer.gacrc.uga.edu) - https://wiki.gacrc.uga.edu/wiki/Transferring_Files
- [Rclone](https://rclone.org/) - CLI (command line interface) software for file transfer and management.

## Naming Files

- [How to name your files](http://www2.stat.duke.edu/~rcs46/lectures_2015/01-markdown-git/slides/naming-slides/naming-slides.pdf) _by Jenny Bryan_.
- [Best practices for file naming](https://library.stanford.edu/research/data-management-services/data-best-practices/best-practices-file-naming) - _Stanford Library_
- [brename](https://github.com/shenwei356/brename) -  A command-line tool for safely batch renaming files/directories via regular expression.

***


# Git and Version Control

- [A Quick Introduction to Version Control with Git and GitHub](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004668), _Blischak et al._ (2016)
- [Ten Simple Rules for Taking Advantage of Git and GitHub](https://journals.plos.org/ploscompbiol/article?id=10.1371%2Fjournal.pcbi.1004947), _Perez-Riverol et al._ (2016)
- [Software Carpentry git Novice Lesson](http://swcarpentry.github.io/git-novice/)
- [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/) _by Chris Beams_
- [Git and GitHub with R](https://happygitwithr.com) 
- [GitHub Cheat Sheet](https://github.com/tiimgreen/github-cheat-sheet) _by Tim Green_

***

# Statistics

- [Modern Statistics for Modern Biology](https://web.stanford.edu/class/bios221/book/) - _Susan Holmes, Wolfgang Huber_
- [Introduction to Statistical Analysis](https://bioinformatics-core-shared-training.github.io/IntroductionToStats/manual.pdf) - _Mark Dunning, Sarah Vowler_

***


# Unix/Bash

- [A Bioinformatician's UNIX Toolbox](http://lh3lh3.users.sourceforge.net/biounix.shtml) _by Heng Li_
- [Bioinformatics one-liners](https://github.com/crazyhottommy/bioinformatics-one-liners) from _Ming Tang_ 
- [Bioinformatics one-liners](https://github.com/stephenturner/oneliners) from _Stephen Turner_
- [Bash Notes for Professionals](https://drive.google.com/file/d/1EI2vOLD8q3LY1uOf3VIL9f0uQ-fn-7re/view?usp=sharing)
- [Linux Notes for Professionals](https://drive.google.com/file/d/1oa6fWRjLKNf-rd8U9DRk99Z2QbU-VKfw/view?usp=sharing)
- [Advanced Beginner/Intermediate Shell](https://github.com/ngs-docs/2016-adv-begin-shell-genomics)


***

# R

***

# Python


***

# LaTeX


***

# Workflow Languages


# Digital notebooks

## Storytelling

- [Jupyter: Thinking and Storytelling With Code and Data](https://ieeexplore.ieee.org/abstract/document/9387490) by _Granger & Perez_

## R Markdown

## JuPyTer


## Reviews


## Snakemake


***

# Machine Learning

## Machine Learning for Omics data


***

# Data Visualization



***

# Reproducible Research


***

# High Performance Computing (Sapelo2)


***

# Bioinformatics Tools

## General Genomics
* Bowtie
* BCFtools

## Microbiome & Metagenomics
* Kraken2 - Classify sequences as belonging to likely species based off of k-mers
  * Pro tip: Loading the database can take a long time. If doing a lot of different runs, it can be much faster to copy your database to /dev/shm (a virtual RAM disk; basically preloading it) and use the --memory-mapping option.