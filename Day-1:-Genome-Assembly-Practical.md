# _De novo_ assembly of a phage genome


## 1️⃣ Our tool shelf

A very common nightmare for a bioinformatician is the need of installing a new tool.
Thankfully, we have a great friend to help us in doing so: the
**[Miniconda](https://docs.conda.io/en/latest/miniconda.html)**
package manager, that greatly simplifies the installation of packages and even the
installation of multiple versions of the same tool, thanks to the ability (and more
often, the necessity) of confining one or more tools in a dedicated space, called
_environment_.

Your first step is to install Miniconda:

* [Written tutorial](https://telatin.github.io/microbiome-bioinformatics/Install-Miniconda/)
* [Screencast (YouTube)](https://www.youtube.com/watch?v=bbIG5d3bOmk)

Check that the installation was successful by typing:

```bash
conda --version
```

If you see something like _conda 4.9.2_ you got it! If you receive the _command not found_ error
you can try with `source ~/.bashrc`, that will refresh your settings.

To save some typing, it's wise to add the "conda-forge" channel to your configuration,
and optionally also "bioconda":

```bash
conda config --append channels conda-forge
conda config --append channels bioconda
```

If you end your practical now, you already learnt how to install 99% of the tools you might ever need,
and we think it's fantastic.

### Installing mamba

The first package we will install is a faster version of "conda", called "mamba":

```bash
conda install mamba
```

### Getting the workshop files

This repository comes with some scripts, and we will add more during the workshop.
You can download it in your home by

```bash
cd
git clone https://quadram-institute-bioscience/phage-annotation-workshop
```

This will create a `phage-annotation-workshop` directory in your home, and we will
some file it contains later.

## 2️⃣ Getting your raw datasets

### From our kitchen

Dr. Teagan Brown (from Evelien's lab) prepared DNA for sequencing from both 
[phage T4](https://en.wikipedia.org/wiki/Escherichia_virus_T4) and 
[phage T7](https://en.wikipedia.org/wiki/T7_phage). The raw data is 
[**available on Zenodo**](https://doi.org/10.5281/zenodo.5702366).

We can download the files also from the command line as:

```bash
bash ~/phage-annotation-workshop/scripts/get-data.sh
```

### From public datasets (optional)

It can be convenient to download datasets to test our methods on publicly
available repositories. In our case we might want to fish some reads for 
phage T4.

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

Finally, we can download the raw reads providing the accession number.
The `--split-3` switch will tell the program to save the forward
and the reverse reads in two separate files (if they are paired-end
or mate-paired reads), and `--gzip` will produce a compressed output,
that is a good way not to waste space in our system:

```bash
fastq-dump --split-3 --gzip SRR1714822 -O ./raw_reads
```

## :three: The tools we'll use

Sometime it's necessary to create a "workbench" with the tools needed for a task.
Conda allows to create environments. One of the advantages of conda environments
is that they can confine conflicting software in isolated spaces, so we can use
tools that otherwise would not happily coexist in the same machine.

Let's try to create a "denovo" environment with the tools we are going to use:
```bash
mamba create -n Denovo seqfu multiqc fastp unicycler spades prokka blast eggnog-mapper
```
## :four: Preliminary checks



## :five:  Assembly 

## :six: Automatic annotation with Prokka
