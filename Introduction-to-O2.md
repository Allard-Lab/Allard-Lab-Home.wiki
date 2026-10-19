A high-performance computing cluster (HPCC) is a collection of many computers (or "nodes") that are connected together so they can work as an integrated system. This allows the cluster to have far more CPUs, memory, and storage than your laptop or personal computer. They are typically used for work that is too big or slow for a PC, such as:
* processing sequencing data
* large bioinformatics analyses
* running the same analysis on hundreds of samples at once
* large simulations
* machine learning
* any jobs that need hundreds of GB of RAM or multiple days to complete

O2 is Harvard Medical School's HPCC that researchers use for these kinds of computational tasks. 

HMS IT maintains a [wiki for O2](https://harvardmed.atlassian.net/wiki/spaces/O2/overview) where you will also find more information and training materials that go much more in-depth than the information available here. 

## Basics
Sometimes the cluster can be down for maintenance. If you are having trouble connecting, you can [check the cluster status](https://harvardmed.atlassian.net/wiki/spaces/O2/pages/1600651306/O2+Cluster+Status).

If you have question about using the cluster, the first thing to try is to ask Elissa and the next is to [open a ticket with IT](https://harvardmed.service-now.com/stat?id=requests). 

### Accessing the Cluster
If you need an account on O2, you can request [one here](https://ppms.us/harvard-hms/order/?pf=11&service=515) (must have an HMS account).

While HMS provides a "web interface" for using O2 it is highly suggested you avoid using it. Learning to use the **command line interface** (CLI) is preferable for your development as an effective bioinformatician. We have also encountered issues with copy/paste behavior using the web interface that can cause mysterious script failures and much troubleshooting.

To log into the cluster, open your CLI. On a Mac that is the program called "Terminal" (some people prefer to download and use the program "iTerm2") and on a PC it is "Command Prompt" (some people prefer to download and use the program [PuTTY(https://putty.org/index.html) or Git Bash, which comes bundled with [Git for Windows](https://git-scm.com/install/windows)).

Your CLI looks like a big black box you type into. Type `ssh` followed by your net id and then `@o2.hms.harvard.edu`:
```bash
ssh abc123@o2.hms.harvard.edu
```

This should connect you to the O2 cluster. You will be prompted to enter your password and two-factor authentication if you are off-campus. You can set up your personal computer to log in to O2 with the simple command `ssh {netID}` and to bypass the password prompt using the instruction on this page: [[Automated O2 Login]]. 

### User Quotas
Each user has a limited space they are allowed to use on the cluster. There are **multiple locations** available to you as a user on O2, each with their **own quotas**. You can view your quota and space usage using the command `quota-v2` when logged onto O2. 

* 100GB home directory (`/home`)
* 30TB Allard Lab directory (`/n/data1/hms/cellbio/allard`)
    * any files relevant to your research in Allard Lab should be here
    * this is where you will actively use O2 most of the time
* 25TB scratch directory (`/n/scratch`)
    * scratch is for temporary files or working files - any permanent outputs should be copied onto `research.files` once you are done processing them
    * scratch is not backed up
    * files on scratch are deleted if they are not modified for 45 days
* 15TB `research.files` (`/n/files/Cell Biology/AllardLab`)
    * any data should be backed up here immediately upon downloading from the core/sequencing company
    * all files related to your research in the Allard Lab should be backed up here *frequently*
    * all files related to your research in the Allard Lab *must* be saved here, preferably well-organized, before you leave the lab (that includes ending your rotation, even if you intend on coming back)

## Software Management on O2
O2 has a limited number of programs available through modules, which are listed [here](https://harvardmed.atlassian.net/wiki/spaces/O2/pages/1605010115/Currently+Available+Software+on+O2). 

While using pre-installed modules is very convenient, it can also be a nightmare to manage, because these program versions can change automatically as the HMS admin update them, which can break your scripts. 

Instead of using modules, all Allard Lab pipelines utilize the package manager `conda` to manage different environments where sets of programs are installed for different use-cases. Each user must manage their own conda environments. While this might sound daunting and tedious (unfortunately, you are correct), it is a great opportunity to learn how to use conda and understand environment management. This will ultimately serve you well going forward if you ever need to set up these kinds of bioinformatics pipelines and analyses in the future, so it's worth learning even if it's a bit of a pain at first. 

The very first thing you will likely do on O2 is [[install `conda`|Install conda on O2]]. You can find more information about using `conda` on that page. 

You can 
[Automated O2 Login](https://github.com/Allard-Lab/Allard-Lab-Home/wiki/Automated-O2-Login)