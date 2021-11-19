# Try to perform a small MSA

Multiple sequence alignment ([more here](https://en.wikipedia.org/wiki/Multiple_sequence_alignment))
leads to the identification of the homologous regions in a set of sequences, and to
the "edit paths" from one sequence to another.



## The tools

There are different options for MSA, and the ideal choice might depend on
the nature of the dataset (sequence size, dataset size, nucleotide or
protein...) and a good summary of the available options is in this review
[here](https://downloads.hindawi.com/archive/2013/615630.pdf)

During the workshop we will use:

* [MAFFT](https://mafft.cbrc.jp/alignment/software/) for MSA
* [IQTree](http://www.iqtree.org/) for tree reconstruction


## The file formats: MSA

A common output format is "FASTA with gaps":

```text
>seq1
--CAGTCGATCGGTAGCAGCTGACGTAGCAG--GAAGCT
>seq2
GGCAGTCGATC-GTAGCAGCTGACGTAGCAG--GAAGCT
>seq3
--CAGTCGATCGGTAGCAGCTGACGTAGCAG--CTAGC-
```

Another popular format is Phylip.
The format was originally defined and used in Joe Felsenstein’s 
[PHYLIP package](http://evolution.genetics.washington.edu/phylip.html).
The first line specifies we have 5 sequences of 42 residues.

```text
      5    42
Turkey    AAGCTNGGGC ATTTCAGGGT GAGCCCGGGC AATACAGGGT AT
Salmo gairAAGCCTTGGC AGTGCAGGGT GAGCCGTGGC CGGGCACGGT AT
H. SapiensACCGGTTGGC CGTTCAGGGT ACAGGTTGGC CGTTCAGGGT AA
Chimp     AAACCCTTGC CGTTACGCTT AAACCGAGGC CGGGACACTC AT
Gorilla   AAACCCTTGC CGGTACGCTT AAACCATTGC CGGTACGCTT AA
```

## Formats for the tree

The [Newick format](https://en.wikipedia.org/wiki/Newick_format) is another simple text format, but to store trees!