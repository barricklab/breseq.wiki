Our philosophy is that the _breseq_ core executables should have minimal external requirements and maximum compatibility for installation and compilation on a wide range of systems.

In order to ensure this is the case and for maintainability of the code, please follow these coding conventions:

* C++ code
  * In general, follow the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html).
  * Only utilize features available in the **C++11** standard.
  * Do not link to any external convenience libraries (e.g., Boost).
* R code
  * In general, follow the [Google R Style Guide](https://google.github.io/styleguide/Rguide.html).
  * Use only core libraries/functionality included with a base R install.

If you are writing a _breseq_ extension in Python or R, you can utilize whatever other modules are needed for functionality. In these cases, we recommend releasing your code via [PyPI](https://pypi.org/) or [CRAN](https://cran.r-project.org/) to manage requirements.