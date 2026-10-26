Slurm (stands for "Simple Linux Utility for Resource Management") is the open-source job scheduler that runs on O2 (And many HPCs). It has three main jobs:
1. Track resources: which nodes, cores, memory, and CPUs exist and which are busy or free
2. Queue jobs: When you submit a job to Slurm, it will decide which job runs when based on priority and availability of resources
3. Launch and monitor jobs: Slurm assigns compute nodes to your jobs, starts those jobs, and enforces any other limitations you request in your script. It also records and reports what happens with each job. 

As you use the cluster, you will learn how to write an `sbatch` script, which is a script designed to be read by Slurm that gives it all the information it needs to schedule your job for you. You can read up on it, but the best way to learn is through trial and error and using existing scripts as templates. Each Slurm scheduler for different HPCs will need slightly different information and have different options, so you will need to become familiar with O2's particular flavor of sbatch and adapt your scripts in order to use it, even if you have used a Slurm scheduler on a different HPC in the past. 

#### Priority & `FairShare`
Slurm is designed to allocate access to resources fairly (however that is defined by the Resource Computing team that managed it) among all its users. Across a large research institution, demand for compute is almost always higher than supply, so choices must be made about whose jobs are scheduled when and how many resources each user is allowed to use. 

Slurm uses **priority** to determine which jobs are scheduled first. Every pending job is assigned a priority number. Higher numbers run before lower numbers. This is an example of a method Slurm might use, although each individual HPC may alter how priority is calculated:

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