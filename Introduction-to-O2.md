A high-performance computing cluster (HPCC) is a collection of many computers (or "nodes") that are connected together so they can work as an integrated system. This allows the cluster to have far more CPUs (cores), RAM (memory), and disk space (storage) than your laptop or personal computer. They are typically used for work that is too big or slow for a PC, such as:
* processing sequencing data
* large bioinformatics analyses
* running the same analysis on hundreds of samples at once
* large simulations
* machine learning
* any jobs that need hundreds of GB of RAM or multiple days to complete

O2 is Harvard Medical School's HPCC that researchers use for these kinds of computational tasks. O2 also has GPUs, specialized processors that are good for machine learning and graphics-related tasks.

HMS IT maintains a [wiki for O2](https://harvardmed.atlassian.net/wiki/spaces/O2/overview) where you will also find more information and training materials that go much more in-depth than the information available here. 

## Basics
Sometimes the cluster can be down for maintenance. If you are having trouble connecting, you can [check the cluster status](https://harvardmed.atlassian.net/wiki/spaces/O2/pages/1600651306/O2+Cluster+Status).

If you have question about using the cluster, the first thing to try is to ask Elissa and the next is to [open a ticket with IT](https://harvardmed.service-now.com/stat?id=requests). 

### Accessing the Cluster
If you need an account on O2, you can [request one here](https://ppms.us/harvard-hms/order/?pf=11&service=515) (must have an HMS account).

While HMS provides a "web interface" for using O2 it is highly suggested you avoid using it. Learning to use the **command line interface** (CLI) is preferable for your development as an effective bioinformatician. We have also encountered issues with copy/paste behavior using the web interface that can cause mysterious script failures and much troubleshooting.

To log into the cluster, open your CLI. On a Mac that is the program called "Terminal" (some people prefer to download and use the program "iTerm2") and on a PC it is "Command Prompt" (some people prefer to download and use the program [PuTTY](https://putty.org/index.html) or Git Bash, which comes bundled with [Git for Windows](https://git-scm.com/install/windows)).

Your CLI looks like a big black box you type into. Type `ssh` followed by your net id and then `@o2.hms.harvard.edu`:
```bash
ssh abc123@o2.hms.harvard.edu
```

This should connect you to the O2 cluster. You will be prompted to enter your password and two-factor authentication if you are off-campus. You can set up your personal computer to log in to O2 with the simple command `ssh {netID}` and to bypass the password prompt using the instruction on this page: [[Automated O2 Login]]. 

### Nodes
A node is a single computer within the cluster. Each node has its own CPUs and RAM. Nodes are linked together via a network connection. They also share disk space (storage) and are managed by a shared scheduler (Slurm). 

When you first ssh into O2 you land on a **login node**. This is a special node type that has limited CPUs and RAM because it is meant to be used for light tasks, such as looking at your files or scheduling jobs. Multiple users can log into the same login node, so those resources are both limited and shared. Therefore, you should not run any demanding tasks on a login node, including downloading and installing programs or even moving big files around. Those tasks should be performed on a **compute node**. 

**Compute nodes** are the main workhorse of the cluster. When you schedule jobs with Slurm (see more detail below), you are asking the cluster to dedicate a certain number of compute nodes and their cores to a task. Typically you would schedule that job with Slurm and then wait for it launch and finish running, which all happens in the background. If you need to perform a demanding task yourself, such as downloading data, moving big files, or running a program, you can schedule an **interactive job** for yourself, which will allocate a **compute node** to you and allow you to interface with it in a live terminal session. 

You can run a 12-hour interactive session using the following command:
```bash
#12 hour interactive session
srun --pty -t 0-12:00:00 -p interactive /bin/bash
```
If you would like a handy shortcut function for running an interactive session, check out the [[O2 Helper Functions]] page.

If you are ever unsure what kind of node you are on, you can run the command `hostname`. If you attempt to perform a demanding task on a login node, the task may be killed and you will receive an email warning you to use an interactive session instead. Don't worry, this happens to everyone - but try not to do it too much or they will penalize you. 

#### Terminology
At this point, you may be encountering a lot of words you're familiar with but not precisely sure what they mean. You now know a **Node** is similar to your laptop - it is one of many single computers in the cluster. A **CPU** is technically a physical processor chip. A node may have 1,2, or more CPUs. A CPU can contain many **cores**, or independent physical processing units. *However*, when it comes to compute clusters, _CPU_ and _core_ tend to be used *interchangeably* and the hardware definition of CPU is ignored. Thus, when you are requesting resources CPU is interchangeable with core, e.g. `-c 4` ("4 CPUs") means 4 cores, _not_ 4 chips.  

You may have also heard the term "thread", which is a unit of work created by a program that is then handed to the operating system to perform. The ability for a program to create multiple threads for a given computational task is completely dependent on how the program is written and will vary from program to program. A core can only execute one thread at a time, so you should allocate **one core per thread**. If you are now confused, this will make more sense as you start to run your own scripts. For now, just try to remember you should allocate 1:1 cores:threads.

### SLURM
Slurm (stands for "Simple Linux Utility for Resource Management") is the open-source job scheduler that runs on O2 (And many HPCs). It has three main jobs:
1. Track resources: which nodes, cores, memory, and CPUs exist and which are busy or free
2. Queue jobs: When you submit a job to Slurm, it will decide which job runs when based on priority and availability of resources
3. Launch and monitor jobs: Slurm assigns compute nodes to your jobs, starts those jobs, and enforces any other limitations you request in your script. It also records and reports what happens with each job. 

As you use the cluster, you will learn how to write an `sbatch` script, which is a script designed to be read by Slurm that gives it all the information it needs to schedule your job for you. You can read up on it, but the best way to learn is through trial and error and using existing scripts as templates. Each Slurm scheduler for different HPCs will need slightly different information and have different options, so you will need to become familiar with O2's particular flavor of sbatch and adapt your scripts in order to use it, even if you have used a Slurm scheduler on a different HPC in the past. 

#### Priority & `FairShare`
Slurm is designed to allocate access to resources fairly (however that is defined by the Resource Computing team that managed it) among all its users. Across a large research institution, demand for compute is almost always higher than supply, so choices must be made about whose jobs are scheduled when and how many resources each user is allowed to use. 

O2 uses **priority** to determine which jobs are scheduled first. Every pending job is assigned a priority number. Higher numbers run before lower numbers. This is an example of a method Slurm might use, although each individual HPC may alter how priority is calculated:

```
Priority = (age weight × age factor)
         + (fairshare weight × fairshare factor)
         + (job size weight × job size factor)
         + (partition weight × partition factor)
         + (QOS weight × QOS factor)
```

* `age`: time spent waiting in the queue
* `fairshare`: weight given to users or groups based on their recent use of cluster resources
* `job size`: how this is favored depends cluster settings
* `partition`: some partitions are given higher priority than others

The main control levers you have over how quickly your jobs run after you schedule them is managing your `FairShare` factor and your choice of `partition`. Partitions are discussed more in detail below. 

`FairShare` is a factor that applies to the entire Allard Lab group (`allard_coa431`) on O2. This means the entire lab's usage of O2 will change our `FairShare` factor. You can look up the lab's `FairShare` using the command below, or add it as a handy function by following the instructions on the page: [[O2 Helper Functions]].

```bash
'sshare -l --format=Account,User,RawShares,NormShares,RawUsage,NormUsage,EffectvUsage,FairShare,TRESRunMins | awk '\''NR<=2 || /'"$USER"'/'\'''
```

A score of 1.0 means you have the highest priority you can be given. A score of 0.0 means you have the lowest. If you or another lab member has been using the cluster a lot, you will see a low score. The half life of `FairShare` on O2 is very fast - so it will recover quickly if you stop scheduling jobs. Additionally, a `FairShare` of 0 will not block your jobs from running if there are resources for it on the cluster, your jobs will just be prioritized behind other jobs. 

`FairShare` decreases based on the resources you *request*, not necessarily the resources that are *used*. This is because all the resources you request are allocated to you whether you use them or not. For example, if you request 20 cores and 160GB of RAM, but your job only uses 8 cores and 20GB RAM because that's all the program needed, your `FairShare` score is recalculated as if you had used the full 20 cores and 160GB of RAM. Not a big deal for one job, but if you ran the same job on 20 samples, now it's going to start hurting your `FairShare`. Thus, it is a good practice to try to ask for only the resources you need although this is not always easy to do and can slow down your work if you run a bunch of long jobs that ultimately fail due to OOM (out-of-memory) or run out of time before they complete and you have to start them over again. The only way to learn how much memory, time, and cores a given job will need is to become familiar with the program and the data, and even then it isn't always straightforward. There is a whole page dedicated to [[Choosing Resource Allocation on O2 (WIP)]], but if you are not using the cluster heavily (i.e. you are only running a few jobs), just ask for way too much to ensure your jobs will finish.  

#### Partitions
When you write an `sbatch` job you will have to specify which partition O2 should use. Partitions are groups of nodes that have shared rules and characteristics, like specific hardware. The main partitions you will use on O2 are likely `short`, `medium`, `long`, and `priority`. You are also using the `interactive` partition when you run an interactive session, but will never specify it in an `sbatch` script. 

The `priority` partitions runs your job quickly regardless of your `FairShare` score. It is a nice way to run jobs that are too big for an interactive session. The limitation is that you can only have **two active jobs** on the `priority` partition at once, so if you schedule more they will wait in the queue until the active jobs complete. 

On O2, the main difference between partitions is time limit:
* `short` and `priority` have a time limit of up to 12 hours
* `medium` has a time limit of 5 days
* `long` has a limit of up to 30 days. 

Jobs using the `priority` partition have the highest priority, followed by `short` then `medium` then `long`. This means that is you have a big job that would take many days to run in sequence, but you could break it into a bunch of smaller jobs, it would likely end up running faster with each step scheduled to the `short` partition instead of the `long` partition, even if the total runtime is exactly the same. And if some of those shorter steps can be run in parallel, then it becomes much more efficient to use the `short` partition. There is an entire page dedicated to [[Scheduling Jobs on O2 (WIP)]] that provides more details. Again, this is not very important if you are just running a few jobs and you're not in a hurry. Sometimes scheduling a big job to the `long` partition is more straightforward and it can make sense to just do it that way. 

### User Quotas
Each user has a limited space they are allowed to use on the cluster. There are **multiple locations** available to you as a user on O2, each with their **own quotas**. You can view your quota and space usage using the command `quota-v2` when logged onto O2. 

* 100GB home directory (`/home`)
* 30TB Allard Lab directory (`/n/data1/hms/cellbio/allard`)
    * any files relevant to your research in Allard Lab should be here
    * this is where you will actively use O2 most of the time
    * this space allocation is *shared*, this allocation is not per-user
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

The very first thing you will likely do on O2 is [[install conda|Install conda on O2]]. You can find more information about using `conda` on that page. 