# _De novo_ assembly of a phage genome


## Our tool shelf

A very common nightmare for a bioinformatician is the need of installing a new tool.
Thankfully, we have a great friend to help us in doing so: the **Miniconda**
package manager, that greatly simplifies the installation of packages and even the
installation of multiple versions of the same tool, thanks to the ability (and more
often, the necessity) of confining one or more tools in a dedicated space, called
_environment_.

Your first step is to install Miniconda:

* [Written tutorial](https://telatin.github.io/microbiome-bioinformatics/Install-Miniconda/)
* [Screencast (YouTube)](https://www.youtube.com/watch?v=bbIG5d3bOmk)

## Getting a dataset from a public databank

Using a tool like [SRA Explorer](https://sra-explorer.info) we can identify
datasets of interests in the public repositories.
For example, looking for _T4 Phages_ we might end up with the accession number `SRR1714822`.

Let's start creating a directory in the appropriate location where to store our data:
```bash
# First: cd {the place you want to go}
mkdir raw_reads
```

Then we can use a program called `fastq-dump` to download data from the SRA.
First, we need to install it from the BioConda channel as:

```bash
conda install -c bioconda -c conda-forge sra-tools
```

Finally, we can download the raw reads providing the accession number and

```bash
fastq-dump --split-3 --gzip SRR1714822 -O ./raw_reads
```
```