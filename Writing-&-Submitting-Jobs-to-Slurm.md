### Partitions
When you write an sbatch script you will have to specify which partition O2 should use. Partitions are groups of nodes that have shared rules and characteristics, like specific hardware. The main partitions you will use on O2 are likely `short`, `medium`, `long`, and `priority`. You are also using the `interactive` partition when you run an interactive session, but will never specify it in an `sbatch` script. 

The `priority` partitions runs your job quickly regardless of your `FairShare` score. It is a nice way to run jobs that are too big for an interactive session. The limitation is that you can only have **two active jobs** on the `priority` partition at once, so if you schedule more they will wait in the queue until the active jobs complete. 

On O2, the main difference between partitions is time limit:
* `short` and `priority` have a time limit of up to 12 hours
* `medium` has a time limit of 5 days
* `long` has a limit of up to 30 days. 

These main partitions on O2 all have the same memory (250GB) and core (20) limits, which is somewhat unusual for a cluster. There are special partitions on O2, which you can read about [here](https://harvardmed.atlassian.net/wiki/spaces/O2/pages/1586793641/How+to+choose+a+partition+in+O2).

Jobs using the `priority` partition have the highest priority, followed by `short` then `medium` then `long`. This means that is you have a big job that would take many days to run in sequence, but you could break it into a bunch of smaller jobs, it would likely end up running faster with each step scheduled to the `short` partition instead of the `long` partition, even if the total runtime is exactly the same. And if some of those shorter steps can be run in parallel, then it becomes much more efficient to use the `short` partition. There is an entire page dedicated to [[Scheduling Jobs on O2]] that provides more details. Again, this is not very important if you are just running a few jobs and you're not in a hurry. Sometimes scheduling a big job to the `long` partition is more straightforward and it can make sense to just do it that way. 