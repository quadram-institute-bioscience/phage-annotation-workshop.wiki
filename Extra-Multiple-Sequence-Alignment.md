# Try to perform a small MSA

Multiple sequence alignment (
[more here](https://en.wikipedia.org/wiki/Multiple_sequence_alignment) and a review
[here](https://downloads.hindawi.com/archive/2013/615630.pdf))
leads to the identification of the homologous regions in a set of sequences, and to
the "edit paths" from one sequence to another.

A common output format is "FASTA with gaps":

```text
>seq1
--CAGTCGATCGGTAGCAGCTGACGTAGCAG--GAAGCT
>seq2
GGCAGTCGATC-GTAGCAGCTGACGTAGCAG--GAAGCT
>seq3
--CAGTCGATCGGTAGCAGCTGACGTAGCAG--CTAGC-
```


## The tools

