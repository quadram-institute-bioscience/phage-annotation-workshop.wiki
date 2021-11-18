# Trying a hybrid assembly

Combining long reads from Oxford Nanopore and the shorter but high-quality reads from Illumina we might get very good results. This is a very well established procedure for bacterial genomes, and now - with the latest flowcells from ONT - even "Nanopore only" assemblies are not too expensive.

With phages, it's relatively less explored for several reasons: their very small genome size requires a very low coverage and it can be just easier to stick to short reads: they can (as we saw on our Day1) assemble the whole genome perfectly.

## Unicycler

A pipeline that can combine both long reads an short reads is [Unicycler](https://github.com/rrwick/Unicycler).

Let's try it:

```bash
# Remember to activate the appropriate conda environment!

unicycler -1 /data/reads/illumina/T4_R1.fastq.gz -2 /data/reads/illumina/T4_R2.fastq.gz \
  -l /data/reads/ont/T4-ONT.fastq.gz -o T4-hybrid -t 8 
```

We supply both the two paired end Illumina files (with `-1` and `-2` respectively) and the long reads (with `-l`).
The output will be saved in a new directory we specify via `-o`.

## The output files

