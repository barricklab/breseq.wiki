## Developing _breseq_ modules
You are creating a Python or R package that operates on the output of _breseq_ runs. These tools may require the installation of other programs (e.g., Circos, de novo assemblers).

1. Install _breseq_ as shown below for developers or you can download the most recent [release version](https://github.com/barricklab/breseq/releases) and install it via [these instructions](http://barricklab.org/twiki/pub/Lab/ToolsBacterialGenomeResequencing/documentation/installation.html).

### Developing Python modules

If you are developing code that reads in `genomediff` files output by _breseq_, then we recommend that you use the [`genomediff` Python module](https://github.com/barricklab/genomediff-python) for this purpose rather than re-inventing the wheel. If you need to update the functionality of the `genomediff` parser package, we maintain a [fork here](https://github.com/biosustain/genomediff-python).

## Developing _breseq_ core code
You are coding in C++ to change the core `breseq` and/or `gdtools` commands.

1. You must clone the [GitHub repository](https://github.com/barricklab/breseq). (Do not download a release version.)
1. Follow the instructions in the [`DEVELOPER` text file](https://github.com/barricklab/breseq/blob/master/DEVELOPER) in the main directory of the repository.

## All developers
You should familiarize yourself with how _breseq_ works and its output files by completing these activities that can be found in the _breseq_ documentation:
1. [Test Drive](http://barricklab.org/twiki/pub/Lab/ToolsBacterialGenomeResequencing/documentation/test_drive.html)
2. Tutorials: [Clonal Samples](http://barricklab.org/twiki/pub/Lab/ToolsBacterialGenomeResequencing/documentation/tutorial_clones.html) | [Mixed Populations](http://barricklab.org/twiki/pub/Lab/ToolsBacterialGenomeResequencing/documentation/tutorial_populations.html)

## Contributing code

We welcome your contributions! You can check out suggested [coding projects](https://github.com/barricklab/breseq/issues?q=is%3Aissue+is%3Aopen+label%3Acoding-project) or [look for bugs to fix](https://github.com/barricklab/breseq/issues). Please comment on these if you are working on them so that we can avoid duplicating efforts and provide guidance.

To contribute your code, you should:
1. [Fork the _breseq_ repository.](https://help.github.com/en/articles/fork-a-repo)
2. Work on your code, create tests for the code, have others try out the code... 
2. [Submit a pull request to the _breseq_ repository](https://help.github.com/en/articles/creating-a-pull-request-from-a-fork), so that it can be integrated into the project.