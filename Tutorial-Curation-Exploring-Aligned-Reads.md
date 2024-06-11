[Back to the Main Curation Tutorial Page](Tutorial-Curation)

The curation cycle begins with examining the HTML output of _breseq_ and trying to figure out what has happened.

## Exploring aligned reads

The `run/data` folder includes full information about how reads were aligned to the reference genome in `BAM` format and a version of the reference genome that has been converted to `GFF3` format. You can use these files to further explore the aligned reads, which can be helpful when resolving certain types of mutations or unexpected discrepancies between samples in the presence/absence of a specific mutation.

## _breseq_ utility subcommands

You'll generally want to run these commands from a directory that includes the `data` folder output by _breseq_ within it. This saves you from having to specify the paths to the `BAM` and `GFF3` files.

### `breseq bam2aln`

The first _breseq_ utility subcommand creates an HTML alignment of reads overlapping the specified coordinates. Run it with no arguments to se the help.

```bash
breseq bam2aln
```

Let's examine data from this clone: A+6_75000_gen_LTC-0000023. There's a marginal prediction of a 70.3% mutation at position 2,058,711 in the _wcaI_ gene. Is it real? Let's look at reads overlapping just this position.

```bash
cd [directory containing data folder output by breseq run]
breseq bam2aln REL606:2058711-2058711
```

The format is `seq_id:start-end`. 

In this case `REL606` is the sequence id (seq_id) for the chromosome of _E. coli_ in our input reference sequence file. If you are unsure what the `seq_id` is for your reference genome (or a contig or plasmid), open up the GFF3 file and look at it.

You don't want start and end to be very different for this command, as the number of reads can become very large that overlap a large region.

### `breseq bam2cov`

The second _breseq_ utility subcommand creates coverage plot of reads overlapping the specified coordinates. Run it with no arguments to see the help.

```bash
breseq bam2cov
```

Again, let's examine data from this clone: A+6_75000_gen_LTC-0000023. There's something going on with an unassigned junction near position 240,527 in the _yafT_ gene. Let's check out the coverage.

```bash
breseq bam2cov REL606:238527-242527
```

There is also a handy "tiling" mode for `bam2cov` which outputs zoomed in coverage files. Scanning through these can help you notice types of mutations that may not be detected automatically by _breseq_ and require curation. Currently, this includes duplications/amplifications that are caused by recombination between elements that are longer than the reaad length (commonly IS-element copies).

The syntax looks like this (when run from the main directory containing `data`):
```bash
mkdir cov
breseq bam2cov -x cov/tile --tile-size 10000 --tile-overlap 2000 -p 1000 -a
```
Notice that we are creating a new directory called `cov` to put all the output into.

With these options, each plot has a width of 10,000 base pairs plotting 1,000 total points, and adjacent plots overlap by 1,000 base pairs (half of the 2,000 option on each side). The `-a` means to show the average coverage across the whole genome as a horizontal line. Because the scale of each plot can change, having this line in all the plots can make it easier to notice changes. 

To keep the scales the same across all the plots, you can use an additional `-s` option (read the help to understand what value to use). To make the output less cluttered, you can also use the `-1` option to only show the total coverage (and omit showing separate lines for top-strand and bottom-strand coverage).

## Using IGV

The Integrative Genomics Viewer (IGV) allows you to view aligned reads interactively (you can scroll around and change how they are displayed. Any _breseq_ run creates the files you need to load to do this in the `data` folder.

See the [relevant section of the _breseq_ manual](Output#viewing-output--aligned-reads-in-the-igv) to learn how!

## Some common cases

### IS element insertion plus adjacent IS

### Gene conversions of rRNA operons or other repeats

### Duplications/Amplifications

The full [GenomeDiff File Format specification](GenomeDiff-File-Format)

