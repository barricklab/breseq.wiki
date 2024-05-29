[Back to the Main Curation Tutorial Page](Tutorial-Curation)

The curation cycle begins with examining the HTML output of _breseq_ and trying to figure out what has happened.

## Exploring aligned reads

The `run/data` folder includes full information about how reads were aligned to the reference genome in `BAM` format and a version of the reference genome that has been converted to `GFF3` format. You can use these files to further explore the aligned reads, which can be helpful when resolving certain types of mutations or unexpected discrepancies between samples in the presence/absence of a specific mutation.

## _breseq_ utility commands

You'll generally want to run these commands from a directory that includes the `data` folder output by _breseq_ within it. This saves you from having to specify the paths to the `BAM` and `GFF3` files.

The first command creates an HTML alignment of reads overlapping the specified coordinates.

```bash
breseq bam2aln
```
REL606 is the sequence id (seq_id) for the chromosome of _E. coli_ in our input reference sequence file. If you are unsure what the `seq_id` is for your reference genome (or a contig or plasmid), open up the GFF3 file and look at it.

```bash
breseq bam2cov REL606:
```
The default format is....

To dive into the data in ways that _breseq_ didn't output for you, a few utility commands are useful, and sometimes you may want to 

## Using IGV

See the relevant section of the manual.

## Some common cases

### IS element insertion plus adjacent IS

### Gene conversions of rRNA operons or other repeats

### Duplications/Amplifications

The full [GenomeDiff File Format specification](GenomeDiff-File-Format)

