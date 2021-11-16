# Installing Phage Term

[PhageTerm](https://sourceforge.net/projects/phageterm/) is a tool to analyse the
structure of phage assemblies based on the sequence coverage.

A common way to use it is via a Galaxy server, but a version is available to install
as a tool.

## Get the tool

The [tool can be downloaded](https://sourceforge.net/projects/phageterm/) from Source Forge.

## Install the requirements

Using Miniconda we can create a dedicated conda environment
to run PhageTerm:

```bash
mamba create -n phageterm  python=2.7 matplotlib numpy pandas scikit-learn scipy statsmodels reportlab
```

## Run the program

First, we need to activate the environment:

```bash
conda activate phageterm
```

Then we can run the program as:

```bash
python2 path/to/PhageTerm.py -f {FORWARD_READS} -p {REVERSE_READS} \
  -r {REF_GENOME} -c {CORES} -n {PHAGE_NAME}
``` 
