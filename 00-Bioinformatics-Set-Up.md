To do bioinformatics on O2, the Allard Lab uses `conda` to manage program environments, instead of relying on modules.

You will see a lot of information about how O2 has pre-installed modules. These are convenient, but come with some downsides. Because they are maintained by the cluster administrators, versions can change, modules can be deprecated or removed, and your bioinformatics workflows can break whenever there is an unexpected update.

To avoid this, and to make your work more transferable between institutions (as you will inevitably go on to work at other research institutions or companies one day!), it is a good idea to learn how to install, organize, and manage your own program environments.

## Conceptual Background
The terms "program," "package," and "software" are often used interchangeably to refer to a set of code that performs certain tasks and produces outputs when given specific inputs. Any given program is written in one or more programming languages, such as C++, Python, R, etc., and it often relies on *other* programs for functionality. When a program needs other programs in order to run properly, these are referred to as "dependencies." In order to run a program, you need to install it and *all of its dependencies*.

The [[00a Install conda (only once)]] page will help you install `conda`, a package and environment manager. Why do you need one? If you have ever used R, you may be familiar with having to install packages once and then load them at the beginning of every session. You may have also experienced packages interfering with one another in this context. Sometimes they use the same function names, or sometimes you can't use the right version of a package because other packages you have already installed depend on different versions. A package manager helps solve these problems by installing programs along with the correct versions of their dependencies, and by letting you keep different sets of programs in separate environments so they don't conflict with one another.

### Examples
It can be a good idea to keep the packages used for a certain kind of analysis together in a single `conda` environment. For example, I use a `conda` environment called `ncbi` when I'm downloading and processing GenBank data. It contains NCBI's dedicated tools for searching and downloading datasets, plus a few additional tools I commonly use:
```yaml
name: ncbi
channels:
  - conda-forge
  - bioconda
dependencies:
  - ncbi-datasets-cli
  - gffread
  - biopython
  - emboss
  - perl-bioperl
  - entrez-direct
  - sra-tools
  - unzip
```

I keep a separate `conda` environment for transcriptome assembly with EvidentialGene:
```yaml
name: evigene
channels:
  - conda-forge
  - bioconda
dependencies:
  - rnabloom=2.0.1
  - cd-hit=4.8.1
  - perl
  - blast=2.17.0
  - python
  - spades=4.2.0
  - exonerate=2.4.0
  - trinity=2.15.2
```

## Allard Lab Program Management
On O2, each user has their own `conda` installation and maintains their own `conda` environments. Because the Allard Lab has shared pipelines, a few `conda` environments must exist under specific names in order for those pipelines to function. These include `transcriptomes`, `annots`, and others. The instructions on this wiki will help you create these environments.

Some programs cannot be installed with `conda`, so we keep additional shared programs in two places:

1. **The Allard Lab singularity container**, located in `/n/app/containers/shared/allard/`. You must submit a ticket with IT to have programs installed here.
2. **The lab programs directory**, located at `/n/data1/hms/cellbio/allard/lab/programs`. These are programs that have been manually installed on O2 and can be accessed by everyone in the lab. Use this location only as a backup to `conda`, because manually installed programs are more difficult to call and update than those installed via `conda`.