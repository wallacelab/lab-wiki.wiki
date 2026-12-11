# Wallace Lab Notebooks

Welcome to the Wallace Lab! Since 2025, we have been using Github as our electronic lab notebook. This allows them to be searchable, sharable, and backed-up, and helps keep the records of all the lab's work in a a single place. 

This document (and repo) exist to help you learn our lab's method for keeping notebooks. (It's also useful to remind yourself once in a while to make sure you're still following protocol.) Please read it carefully, check out the examples, and keep your own notebook up to date.

## Purpose of a lab notebook

Your lab notebook is _the_ record for your research. In extreme cases, lab notebooks can even be brought out in court cases as evidence of who did what research first, who deserves credit (and patents), etc. Although that's uncommon, you should treat your lab notebook as a crucial, _legal_ record of your work in the lab. It should contain a record of all you do.

Your notebook is also the record that you and others will consult when writing up manuscripts, replicating results, or trying to improve on protocols. In short, it is a **comprehensive** record of what you have done. It is not just shorthand notes to yourself; you should be able to hand it to a new lab member and have them reproduce any of your work based on what you've written in it. That requires very thorough documentation, much more than most people are used to doing.

## How this notebook is organized

Each lab member keeps one notebook repo in the Wallacelab organization, named `notebook-firstname-lastname` (e.g., `notebook-barbara-mcclintock`). You are assigned one when you join. It is the authoritative record of your work in the lab. Keep other notes if you like, but this repo is the record. The structure follows [Scroggie et al. 2023](https://pubs.rsc.org/en/content/articlelanding/2023/dd/d3dd00032j).

| Level | What it is | How to use it |
|---|---|---|
| **Repo** | Your single lab notebook | A narrative of what you did, with enough detail for someone else to recreate it. Computational projects still get their own separate repos. |
| **Projects** | GitHub Projects tab | One per overarching goal. Expect 1–3 active at a time. |
| **Issues** | One line of investigation each | Record what you did, why, and the experimental details, plus key figures and graphs. Assign each Issue to a Project. Custom labels are optional. When the work is done, add a final summary of what you learned and close the Issue. |
| **Overview Issue** | One per Project, acting as a table of contents | Each time you close an Issue, add 1–3 sentences and a key figure or two. Keep it short enough to scan for what you need. |

### Workflow

1. Create a Project for your goal, and an Overview Issue inside it.
2. Open an Issue for each experiment or set of experiments, and log steps as you go.
3. Close the Issue with a final summary.
4. Add a short entry to the Overview Issue.

## How to keep a lab notebook in general

The primary keys to keeping a lab notebook are consistency, accuracy, interprebility, and thoroughness.

- **Consistency** means you update it regularly. Depending on your work, you may only need to update 1-2 times per week, or you may need to update it multiple times per day so you don't forget key details. When in doubt, better to update too much than too little, and anything less than weekly is unacceptable.
- **Accuracy** means the lab notebook is correct. Make accurate notes, fix errors when you find them (and add notes to that effect), and make sure any changes get recorded.
- **Interprebility** means that someone else can read your notes and understand what you mean. Some specific examples:
  - _Define any unusual terms_ or acronyms the first time you use them in a notebook. (Specifically, in each Issue.)
  - _Label your graphs and images_ with easily understood labels, or provide a key underneath them where you explain what they mean.
  - _Include reminders_ for why you did antyhing unusual or out of the ordinary
- **Thoroughness** means that everything gets recorded, even (or especially) the things that don't work. If you did it as part of your work in the lab, there should be a record of it _somewhere_ in your lab notebook.

For additional guidance, please read these resources (also mentioned in the Lab Manual):
- [Keeping an Electronic Lab Notebook](https://oir.nih.gov/system/files/media/file/2024-07/best_practices-keeping_eln-trainee_0.pdf) (NIH Office of Intramural Training & Education)
- [Keep a Good Lab Notebook!](https://michmed.service-now.com/sys_attachment.do?sys_id=378483b8fbc06a50612ff94265efdc31) (Yongqun He, University of Michigan Medical School)

## How to keep a lab notebook in Github

Github wasn't designed to keep electronic lab notebooks, but as [this article](https://pubs.rsc.org/en/content/articlelanding/2023/dd/d3dd00032j) by Scroggie et al. points out, you can use its features as one. In the Wallace lab, we've taken their advice and mixed it with our own experience to create the following standard operating procedures (SOPs) for keeping an electronic lab notebook in Github.

### Notebook components

![image](https://github.com/wallacelab/notebook-example/blob/c7b20316e2fc64de39ff917c80f3759ef5984a31/images/repo-annotated.png)

We use the following parts of Github to keep notebooks. Each of these will be explained in more detail below.

- **Repository** - Each repository ("repo") is a single person's lab notebook, all part of the Wallace Lab organization. Dr. Wallace's notebook is at [notebook-jason-wallace](https://github.com/wallacelab/notebook-jason-wallace), for example, and everyone's follows the same naming pattern (notebook-firstname-lastname).
- **Markdown files** - Repos can store many different files, but for a lab notebook you're mostly going to focus on Markdown files (like the one you're currently reading). These files are used to organize your projects and provide a table of contents to the actual Issues (below) that are your notebook entries.
- **Issues** - Issues are a Github feature that is designed to track bugs and other issues in software development. We use them as your notebook entries, with each issue being a self-contained part of your project.

The following components are _not_ part of making your lab notebook:

- **Projects** - While powerful, we found Github Projects hard to use, especially since the interface often assigns a Project to the Wallacelab organization and not a specific notebook.
- **Wiki** - We maintain a [Lab Wiki](https://github.com/wallacelab/lab-wiki) in a different repo (and you should definitely read it), but your own notebook shouldn't use a wiki.
- **Other repo files** - Aside from the markdown files mentioned above, we don't really use the repo to store other files (scripts, images, Excel files, etc.).
  - _Exception_: If you want to use the repo to store images and other files referenced in your lab notebook, you can. This is just to collect them. They should be clearly organized into subfolders and clearly labeled, and kept relatively small. Analysis pipelines should _never_ go in your lab notebook, instead having their own repo that you can link to from the relevant notebook entries.
 
In-depth descriptions for each of the components we use are below:

### Repository

For your lab notebook, the actual repository (repo) is pretty minimal. It should contain one or a few markdown files that are the index to your Issues and not much more. (This is in contrast to an actual project repo, which should be full of code, scripts, and key intermediate/output files.)

The markdown files kept in your notebook are mostly indexes to the Issues (below) wherein you keep all the actual notebook information. There are basically two options for how to do this:

**Option 1: Single file**

In this case, you only have a single file (README.md) that contains links to all your Issues. Use headers and explanatory text to organize this file so it's easy to navigate; nothing is wore than a long list of links with no expanatory text.

**Option 2: Multiple files**

In this case, you have multiple markdown files, each of which is indexing a separate project. (This is most useful for people who have a lot of projects or Issues, so that putting them all in one page becomes hard to work with). Each project file should be organized with the list of linked Issues and explanatory text, while the main README.md serves as an index to the different projects. (Meaning that instead of linking to Issues from it, you link to the markdown files for each individual project.)

### Issues

![image](https://github.com/wallacelab/notebook-example/blob/c7b20316e2fc64de39ff917c80f3759ef5984a31/images/issues-annotated.png)

Issues are the core of your lab notebook. Each Issue should represent a (relatively) self-contained part of your project, like a line of investigation, a step in a pipeline, etc. (For example, if your project is "Genome-wide association in barley", you might have individual issues for "2026 field season", "Barley GWAS genotyping", "Phenotype quality control (Barley 2026)", and "Barley GWAS".) The goal is that each Issue should be relatively self-contained, so that someone navigating your table of contents can quickly identify which part they're looking for without having to guess-and-check a dozen false starts. Also, if you have a protocol you use a lot, it's easiest to have that as its own Issue that you can simply reference each time you use it.

Some guidelines on Issues:
- **Naming**: Please give each Issue an informative name, especially if you have multiple similar projects. Three Issues all called "Genotyping" don't help us very much.
- **Indexing**: All Issues should be linked off your markdown Table of Contents (see prior section)
- **Length**: There's no hard limit to how big (or small) your Issues should be; making each of them a conceptually self-contained unit is the most important. (Though if you're getting above 20-30 entries in an Issue, maybe it's time to split it.)
- **Labels**: Github lets you make custom labels to apply to Issues. Please use these as an extra layer of classification to organize your Issues. Aside from a label for each project, other useful ones are "Protocol", "Needs follow-up", "Preliminary Data", "Temporarily Paused", or other similar flags to help you track them.

## Lab Notebook Examples

TODO - Toy examples of Issues here, including protocols, labels, sub-issues, etc. Or just link to relevant ones in another notebook

TODO - Rough out some TOCs to use, including an all-in-one and a subset-style one

[Dr. Wallace's Notebook](https://github.com/wallacelab/notebook-jason-wallace) - Yes, even the PI has to keep a notebook. If you follow the pattern he uses, you can be confident you're doing it how he wants.

## Help with Markdown syntax

On Github, files are formatted using Markdown, a simplified syntax for specifying things like bold, italics, lists, etc. If you are unfamiliar with Markdown, here are some guides that can help you learn the syntax:
* [Readme Markdown Syntax](https://github.com/darsaveli/Readme-Markdown-Syntax) - A simple and straightforward guide to markdown syntax.
* [Markdown Cheat Sheet](https://github.com/adam-p/markdown-here/wiki/markdown-cheatsheet) - Similar to the above, a basic listing of the most common markdown methods.
* [Github Docs](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) - Official documentation on how to use markdown on Github. (Placed last because it's the most complex.)