***

# High Performance Computing (Sapelo2) 
## SAPELO2 HIGH PERFORMANCE COMPUTING BASICS
If you’re planning on doing bioinformatic analyses, I STRONGLY recommend getting an account on the HPC. If used correctly, it can really speed up your analyses, and it is **WELL WORTH YOUR TIME** to learn how to use it efficiently. GACRC provides free initial training to get you started and explain the HPC structure and how to use the system Plus it’s free for students!
* [Georgia Advanced Computing Resource Center (GACRC) Wiki](https://wiki.gacrc.uga.edu/wiki/Georgia_Advanced_Computing_Resource_Center) - The main wiki page for the GACRC, which manages the Sapelo2 cluster. You can find lots of helpful resources, tutorials, and FAQs from here.
## TOOLS
**Bash:** You need to have some base knowledge of bash to interact with the HPC. It is entirely command line. If you need a primer Dr Wallace recommends the Software Carpentry module “The Unix Shell”. If you have a Unix-based machine (Mac or Linux) you can simply connect with ssh! 
```bash
ssh UGAMyID@sapelo2.gacrc.uga.edu
```
- [Bash Basics](https://swcarpentry.github.io/shell-novice/)

**SLURM:** This is more a set of functions that allow you to submit HPC jobs and check on the status of what you are running on the HPC. The key functions are sbatch <JOB> to submit a script, squeue -u <USERNAME> to check on your jobs, and scancel <JOB#>  to cancel a job.

**VSCODE:** An integrated development environment similar to Rstudio that allows you to connect to the HPC, and your file system, transfer files and write code all in one place. It has a bit of a learning curve but it is currently the most common way to interact with the HPC. Most folks in the lab use this method to interact with the HPC and I would recommend if you are just starting out. I personally don’t use this method because I think it is bloated and I don’t use a lot of the features.

**PUTTY:** A truly barebones means by which to interact with the HPC. I like the simplicity of this method and I don’t really use a lot of the features of VSCODE so I actually use this method. I appreciate simple things!

**WinSCP:** This tool is a Windows tool for transferring files between the HPC and your local machine. It has putty integrated into it. There are some advanced features but really I appreciate the simple drag-and-drop utility that lets you quickly transfer files. It also has simple built-in text editors that are convenient for adjusting small scripts or parameters. BE WARNED! This tool is inefficient with large files so if transferring anything larger than a couple of Gigabytes I recommend using a different tool like Globus or Cyberduck. NOTE: When connecting WinSCP (or VSCODE) to the HPC for the purpose of transferring files be sure to connect to the data transfer (xfer) nodes that are designed for this purpose.

**RStudio:** This is an integrated development environment similar to VSCODE but is used specifically for interacting with R. Learn it. Dr Wallace and I recommend the Software Carpentry module “R for Reproducible Scientific Analysis” It is powerful for both analysis and data wrangling (basically anything numeric). HOWEVER, if you’re messing with TEXT… Do not use R, use Python, or if you’re feeling archaic Perl which has solid text processing features.
- [R Basics](https://swcarpentry.github.io/r-novice-gapminder/)

## HPC QUICK START  
  - (https://wiki.gacrc.uga.edu/wiki/Running_Jobs_on_Sapelo2)
1. **Login to the HPC**  
 Use Bash, PuTTY & WinSCP, RStudio, or VSCode. You’ll need:
 - MyID and password.
 - Duo (2-factor) authentication.  
   Passcode or option (1-3):
 1. Duo Push to XXX-XXX-4304
 2. Phone call to XXX-XXX-4304
 3. SMS passcodes to XXX-XXX-4304


 **Note**: A VPN connection is required for off-campus login.

2. **Navigate to the Scratch Directory** 
This is just a simple cd command to get to scratch. 
```bash
cd /lustre2/scratch/USERNAME
```
3. **Start an interactive session**
When you first log in you will be in the “login node” in your home directory. You DO NOT want to run programs on the login node. You will be reprimanded as the login node is for, you guessed it, logging in. Draining the resources of the login node by running programs will slow things down for everyone trying to work on the HPC which is not courteous.

To get around this we need to start an “interactive session” which is your own little environment where you can work and run programs without impacting other users. To make one run the command below…
```bash
interact --mem 4gb
```
This sets up an interactive session with 4 Gb of ram which is plenty for most applications unless you are working with large files.
4. **Run your programs**
**There are many preinstalled programs on the HPC called modules. They are simple and efficient ways to run commonly used software.**
To see what modules are installed in the HPC run...
```bash
ml av
```
To load modules use the simplified "ml" command...
```bash
ml <MODULE>
```
The HPC is separated into partitions that are used for different things.  batch is the standard partition, 
MAX RESOURCES 120GB of RAM, 64 cores
If you need more memory for a particular task you may need the highmem partitions.
highmem_p, MAX RESOURCES 990GB RAM, 64 cores
hugemem_p, MAX RESOURCES 2000GB RAM, 32 cores
If a job is taking a long time to run, first check that things are running correctly and consider more efficient ways of solving the problem. If you still need long runtimes use the partitions below. These may be necessary for things like training AI models and such.
For extended time runs (30 days) use...
batch_30d is the standard partition, MAX RESOURCES 120GB of RAM, 64 cores
highmem_30d_p, MAX RESOURCES 990GB RAM, 64 cores
hugemem_30d_p, MAX RESOURCES 2000GB RAM, 32 cores

<img width="258" alt="Screenshot 2025-04-25 at 2 58 00 PM" src="https://github.com/user-attachments/assets/0953ec79-69e1-45a3-b187-59e69f822a2f" />


You submit jobs to the HPC using a special shell script I call a SLURM script. this script has a special header with information about the job you are trying to submit. Below is an example of a basic SLURM script to get you started…

```bash
#!/bin/bash
# The shebang line specifies the shell to be used for the script execution.

# SLURM directives (all start with #SBATCH) to specify resource requests and other settings.

# Job name
#SBATCH --job-name=example_job    # Replace 'example_job' with a descriptive name for your job.

# Output and error files
#SBATCH --output=job_%j.out       # File to store standard output (%j is the job ID).
#SBATCH --error=job_%j.err        # File to store standard error (%j is the job ID).

# Partition (queue) to submit the job to
#SBATCH --partition=standard      # Replace 'standard' with the name of the partition you want to use.

# Number of nodes and tasks
#SBATCH --nodes=1                 # Number of nodes to use (adjust as needed).
#SBATCH --ntasks=1                # Number of tasks (processes) to run (adjust for MPI or multi-threading).

# Number of CPU cores per task
#SBATCH --cpus-per-task=4         # Number of CPU cores per task (adjust for multi-threaded applications).

# Memory per node
#SBATCH --mem=16G                 # Total memory requested per node (adjust as needed).

# Walltime (maximum runtime for the job)
#SBATCH --time=02:00:00           # Maximum run time in HH:MM:SS format.

# Email notifications (optional)
#SBATCH --mail-user=your_email@example.com  # Replace with your email address.
#SBATCH --mail-type=ALL                     # When to send email: NONE, BEGIN, END, FAIL, ALL.

source ~/.bash_profile		#The source, in this case your bash environment

# Load necessary modules (customize based on your job's requirements)
module load python/3.9               # Example: load Python module.
module load gcc/10.2                 # Example: load GCC compiler.

# Execute the job's commands (replace with your actual job commands)
echo "Starting job $SLURM_JOB_ID on $(hostname)"
python my_script.py                  # Replace with the command to run your job.

# End of script
```
You can submit jobs to the HPC with the simple command
```bash
sbatch JOB.slurm
```
You can submit many jobs at once but be careful. See #6 in the notes and best practices section…

## Notes on Best Practices:
1. BACK UP YOUR WORK!!!!!! Sapelo2 is not a permanent repository, they WILL delete your work if it is older than 30 days and they will not tell you. If you want to keep something BACK! IT! UP! Have AT LEAST 3 copies, one local, one local on an external drive, and one on a remote server in case the building burns down. It is your responsibility as a publicly funded scientist to ensure that your data and analyses are RETRIVABLE, REPRODUCIBLE and INTERPRETABLE in perpetuity. ANYONE should be able to look at your work AT ANY TIME and be able to figure out what you did and how you did it. This level of organization will serve you well throughout your graduate studies and in your future career. DO NOT UNDERESTIMATE ITS IMPORTANCE.
2. Comment your scripts. This is related to backing up your work. Dr Wallace can provide an example of a well-commented script to give you guidance on his expectations. Well-commended scripts allow others to interpret how you conduct your analyses and are REQUIRED. Don’t make Dr. Wallace do program archaeology on your work. It wastes time and It’s not fun.
3. Do not be afraid to contact GACRC for help. They have full-time support staff to help you fix problems that you can’t solve. If something isn’t running that should, or throwing an error that you can’t figure out. Or you can’t install a piece of software you need. Start a help ticket. They will help to the best of their ability. This is an underused resource.
4. Be conscientious of your resource use. Pay attention to how many resources you are requesting in the slurm header. Remember this is a shared resource and you don’t want to request what you are not going to use. Having said that, if you need a lot of resources to run a job, and you’ve ensured that the job will run as efficiently as possible USE THE RESOURCES! The HPC is a computational sledgehammer! You can really get things run fast if you use it correctly.
5. Parallelize. The HPC excels at running a lot of things simultaneously. Be cognizant of when you can break a computational task into sub-tasks to speed things up. This will SIGNIFICANTLY reduce the time required to run jobs if you parallelize at every opportunity.
6. Don’t be afraid to experiment with ways to increase efficiency but be careful. Storytime… When I was in grad school I was experimenting with ways to parallelize scripts on the HPC by writing a program to make thousands of scripts that would map all the RNAseq datasets in NCBI to the maize genome in parallel. I tested it on 5 SRA accessions and it worked fine so I ran all of them… Well, turns out I didn’t disable the email status updates line in my slurm scripts. I then received well over 10,000 status emails and crashed the email server on the HPC which cascaded to crashing the entire HPC…. I contacted the HPC admins to apologize, which they appreciated, and we talked about how to avoid this issue in the future. Ultimately, they wrote a special piece of software in the mail server because of my mistake to prevent this from happening again. The moral of the story is it ok to experiment to speed things up but mistakes can happen, so try to be conscientious of what you are doing. And if you royally screw things as I did, be sure to own up to it, and work with the HPC admins so that they can prevent it from happening again. You never want to be on bad terms with an IT guy. Seriously.

## Quick tips

Here are some quick-tip commands for working on Sapelo2 / with slurm:

### Modules

* **Search for a module**: `module spider [name]`
* **Load Conda**: `module load Miniconda3/4.9.2 # Miniconda 3 for conda environments; check for current version`

### SLURM commands
_Interactive sessions - Good for quickly troubleshooting your script on test data before submitting it for a full job_

* **Interactive session (shortcut)**: `interact`
* **Interactive session (long version)**: `srun --pty  --cpus-per-task=1 --job-name=interact --ntasks=1 --nodes=1 --partition=inter_p --time=12:00:00 --mem=2GB /bin/bash -l  # What the shortcut is actually running`
* **Interactive session (custom long version, IOB node)**: `srun --pty  -p iob_p --mem=128G --nodes=1 --ntasks-per-node=8 --time=12:00:00 --job-name=interactive   /bin/bash -l`
* **Interactive session (custom long version, GPU node)**: `srun --pty  -p gpu_p --mem=64G --nodes=1 --ntasks-per-node=8 --gres=gpu:1 --time=12:00:00 --job-name=interactive   /bin/bash -l`

_Local scratch: a "secret" local scratch drive each node has that you can put things on temporarily. Best for jobs that require a lot of read/write that can cause latency. You MUST copy the things you want off before the job finishes or they'll be deleted. You SHOULD delete all your files off this as the last part of your job. (And beware of letting them pile up; if the drive gets full, your job will crash.)_

* lscratch location (per compute node): `/lscratch`