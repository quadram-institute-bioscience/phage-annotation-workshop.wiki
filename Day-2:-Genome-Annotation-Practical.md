# Finding genes
## ORF calling
The first step in finding genes in genomes, is finding the Open Reading Frames (ORFs). There is currently no consensus on the definition of an ORF which can cause confusion. For the purposes of this training, an ORF is defined as a sequence of DNA in a single frame between a start codon and a stop codon. This means that each stretch of DNA can contain many different ORFs, many of which are nested within larger ORFs.  

#### Exercise 1 (optional)
Take the first 50,000 bp of your phage genome and use the NCBI tool [ORFfinder](https://www.ncbi.nlm.nih.gov/orffinder/) to delineate all possible ORFs in your genome.  
Use phage-appropriate parameters for the ORF length, genetic code and start codons.   
What happens when you change the parameters?  
Do the ORFs predicted here meet our definition of an ORF?
  
## Assigning the Coding Sequences (CDSs)
A protein coding sequence is that section of the ORF delineated by a start codon and a stop codon. But for the CDS to encode actual proteins, there needs to be a bacterial ribosome-binding site (Shine Dalgarno sequence) upstream from the start codon. Look for the consensus sequence `AGGAGG`, or 4-mer or 5-mer permutations of this sequence, predicted in the majority of dsDNA phages [(Krishnamurthy & Wang, 2018)](https://www.sciencedirect.com/science/article/pii/S0042682218300060).

## Combining the predictions
Most annotation tools will combine the ORF calling and CDS calling in one tool, where the software makes the decisions for you. 

#### Exercise 2: Annotation with Prokka
We will use the annotation tool [Prokka](https://github.com/tseemann/prokka) which in our experience works well for the majority of phages in terms of finding the CDSs. 

In our VMs, we have pre-installed the programme. To test if the installation went well and to display the help text, type in the terminal:
````
prokka
````
  
There are quite a few options to choose from here, but not all will be useful at this stage when having a first look. Replace `<phage-name>` with the name of your phage and `<genome-file.fasta>` with the name of the file containing the phage genome. 
````
prokka --kingdom Viruses --gcode 11 --outdir prokka_<phage-name> <genome-file.fasta>
````  


 
