[Back to the Main Curation Tutorial Page](Tutorial-Curation)

In this part of the tutorial, we will automate running the curation cycle on many genomes at once using [_brefito_](https://github.com/barricklab/brefito). What's happening? _brefito_ is a helper script and set of snakemake workflows that make it easier to run these steps on many samples in parallel. Once you set up a control file telling it what to do it generates and runs all of the commands that you need!

## Installing _brefito_

Follow the [directions for installing _brefito_](https://github.com/barricklab/brefito/wiki/Installation).

Since _brefito_ is actively updated (and we might fix bugs while doing this tutorial), consider using the **editable install** instructions. This will make it quicker to update your code to the newest version.

## Setting up the data file

To use _brefito_ you will specify a set of samples and the references and read files that are associated with each sample. This is accomplished by creating a `data.csv` file in the main directory in which you will perform the analysis. For everything in this part of the tutorial we will be describing what you put inside this main directory.

First, read the [_brefito_ overview][https://github.com/barricklab/brefito/wiki/Overview] to learn a bit about the main command and the format of the `data.csv` file. 

A simple template for this file would look like this:
```
sample,type,setting
SAMPLE1,illumina-PE,READPATH1
SAMPLE2,illumina-PE,READPATH2
...
SAMPLEX,illumina-PE,READPATHX
*,reference,REFERENCEPATH
```
But, we need to change the entries in all-caps!

For example, here's how we would set up a run of the A and B clone samples from population A-1. You can do many more than two samples at once using what you will learn here, but at least this will start to show how using _brefito_ can simplify your life.

For purposes of this tutorial, we are going to put all of the input **read files** we need in an `input` subdirectory and tell _brefito_ to use these files. If your reads are online (for example in the SRA or stored on a fileserver that can be accessed publicly or privately through `lftp` there are other ways to set this up described in the documentation that will save you the step of manually having to copy the files to this location.

Since all of our samples are LTEE genomes and the REL606 **reference file** is available online, we will give _brefito_ a URL to download that from. (The URL is complex because it is for a specific version from the [LTEE-Ecoli repository.]())

One trick for paired-end reads is that putting the special wildcard `{1|2}` inside of the `READPATH` makes it match both files with either a 1 or a 2 there, so you can easily specify both FASTQ files for paired-end reads.

So your file might end up looking something like this:
```
sample,type,setting
A-1_75K_clone_A,illumina-PE,input/75K-1A_LTC-0000001_S.R{1|2}.fastq.gz
A-1_75K_clone_B,illumina-PE,input/75K-1B_LTC-0000002_S.R{1|2}.fastq.gz
*,reference,https://raw.githubusercontent.com/barricklab/LTEE/7da91974eafac0c5a8f903ae57275795d4395af2/reference/REL606.gbk
```

To get this to work, you MUST download/copy/move these four files into a new `input` directory that you create within your main directory:
```
75K-1A_LTC-0000001_S.R1.fastq.gz
75K-1A_LTC-0000001_S.R2.fastq.gz
75K-1B_LTC-0000002_S.R1.fastq.gz
75K-1B_LTC-0000002_S.R2.fastq.gz
```

If you had single-end reads, you would specify just `illumina` or `illumina-SE` in place of `illumina-PE`. If you want to combine analyzing FASTQ files from multiple runs (perhaps you didn't get enough coverage the first time), just add extra lines for that sample. You can also specify `nanopore` reads and use these as input. 

>[!TIP]
>_brefito_ takes care of running the right programs to trim different types of reads and setting _breseq_ options to be appropriate. Usually these defaults will work for you, but if you want more control, see the [_brefito_ workflow descriptions](https://github.com/barricklab/brefito/wiki/Workflows).

You could test whether your `data.csv` is set up correctly by running the _brefito_ command that downloads and copies the input files to its particular locations (Remember to activate your _brefito_ conda environment to run this command!)
```
brefito download-data --resources connections=4
```
>[!NOTE]
> The `--resources connections=4` bit is optional. It tells _brefito_ how many downloads is allowed to initiate simultaneously. By default, it is 1. Don't set this too high if you are on a shared machine! Something in the range 4-8 can often speed up the downloads by quite a bit but at some point there are diminishing returns because you only have so much bandwidth in your connection to the internet.

If everything worked, you should now have `reference` and `illumina-reads` subdirectories.

If you get an error, most likely there is something wrong with your paths! Check that the FASTQ files have the right names and are in the `input` directory within the main directory where you are running _brefito_ and have your `data.csv` file.

## Running _breseq_ on all of the samples

Now, running _breseq_ on all samples is as simple as running this command:

```bash
brefito predict-mutations-breseq
```

The output will be in `breseq-references` (_breseq_ run against the files in the `references` directory)

_brefito_ divides up the _breseq_ output into `data`, `gd`, and `html` subdirectories by sample, so that it is easy to grab just the pieces you need. One thing that is nice about the `gd` output directory is that instead of having to rename the `output.gd` from each _breseq_ run to `SAMPLE.gd`, _brefito_ does this for you.

If something goes wrong, check the logs in the `log` subdirectory.

## Additional analysis example: tiled coverage plots

There

```bash
brefito coverage-plots-breseq
```

## Curating GenomeDiff files 

Copy the `breseq-references/gd` directory to XXXXX.

## Re-running _breseq_ to check predictions

```bash
brefito mutate-genomes-gdtools
```

```bash
brefito predict-mutation-breseq-XXXXX
```