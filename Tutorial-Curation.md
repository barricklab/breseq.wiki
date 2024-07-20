_breseq_ can predict many mutations correctly, but it doesn't always find all mutations or get all of the predictions entirely correct! Some human intervention is needed to resolve certain complex cases. 

In this tutorial, we'll cover how you can curate the GenomeDiff files output by _breseq_ so that they are suitable for downstream analyses such as measuring the rates and spectra of mutations in evolved genomes and analyzing whether mutations affecting certain genes are more common in certain treatments.

This tutorial also introduces [_brefito_](https://github.com/barricklab/brefito), a set of Snakemake pipelines that can be used to automate these and other analysis steps. Additionally, it covers several utility commands — for analyzing read alignments in more depth, comparing mutations across samples, constructing mutant genomes, and creating phylogenetic trees — that are useful for checking whether your curated mutation files are 100% correct and consistent.

We'll examine resequencing data from clonal isolates that have evolved for 75,000 generations in the [Long-Term Evolution Experiment with _E. coli_ (LTEE)](https://the-ltee.org).

1. [Running _breseq_](Tutorial-Curation-Running-breseq)
1. [Editing GenomeDiff files](Tutorial-Curation-Editing-GenomeDiff-Files)
1. [Validating your predictions](Tutorial-Curation-Validation)
1. [Exploring aligned reads](Tutorial-Curation-Exploring-Aligned-Reads)
1. [Automating the curation cycle using _brefito_](Tutorial-Curation-Automating)
1. [Common curation cases](Tutorial-Curation-Common-Cases)
1. [Curating _E. coli_ LTEE genomes](Tutorial-Curation-Ecoli-LTEE)