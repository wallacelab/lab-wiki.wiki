When publishing a paper, use this checklist to make sure everything is up to our lab standards. All items should be complete before submission.

## Manuscript

Determine * the core message and key take-homes of the paper.
    * Each key take-home should be supported by a figure or table.
* Pick at least 3 target journals. Choose ones that covers the area you’re publishing on, and try to aim high (=as prestigious as possible), at least for your top choice.
* Write the manuscript. It’s usually easiest to start with the Methods and Results. The Abstract gets written last.
    * Since this often involves a bunch of back-and-forth among coauthors, it’s often easiest to do this on the Cloud, like OneDrive or Google Drive.
* Make sure all your Figures & Tables are cited in the text and that they numbered in the same order they’re cited. 
* Collect all supplemental figures, tables, datasets, and other files.
* Create an accompanying Github repo for the analysis pipeline and figures (see below)
* Post the manuscript to [biorXiv](https://www.biorxiv.org/)
* Get final approval from the senior authors. (Usually Jason; can include other PIs, too.)
* Submit to the journal using their web submission form.

## Github

We believe in reproducible science. Part of this is making your analyses available for others. We do this by making a github repo for each manuscript and including key scripts, metadata, and intermediate files*. To do so: 

* Create a repository on Github. (The lab naming convention is “paper-lastname-description-year”, where ‘lastname’ is your last name, ‘description’ is a 1- or 2- word description of the project, and ‘year’ is the current year. For example, “paper-Wallace-seed-endophytes-2023”)
    * Ideally, this repo should already exist as part of your normal project workflow
* Add scripts, sample metadata, and key intermediate files to repo.
* Create a subfolder of “Manuscript Figures” that contains the scripts and data to reproduce all figures from the manuscript.
* Create a Readme document that describes:
    * The purpose of the study
    * The general workflow (=the major steps you did and why)
    * A brief description of the repo organization (folders and locations of key intermediate files)
    * Instructions for running the analysis.
* Clone the repo to a different computer and confirm
    * You can successfully run all the workflow scripts, starting at raw data (if possible), or at the earliest key intermediate file.
    * You can successfully reproduce all the manuscript figures using only the contents of the “Manuscript Figures” folder.

_* A “key intermediate file” is a partially processed dataset that usually represents a major milestone in the analysis pipeline. Raw genomics data is often too big for Github, but with key intermediate files you can still reproduce the entire analysis after that point. In transcriptome or microbiome analyses, for example, the raw and filtered count tables are key intermediate files._



