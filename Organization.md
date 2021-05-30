There are several levels of organization.

# Organization of code and data

A *code artifact* is any piece of code (whether in R, bash, LaTeX, or something else). A *data artifact* is any file output by a code artifact. There are a few different types of code and data artifacts.

**Data artifacts:**

* *Datasets.* A dataset is any representation of the data produced by a biological experiment (e.g. a gene-by-cell expression matrix). Note that this category includes real datasets only and therefore excludes simulated data.
* *Results.* A result is any data artifact that is neither a dataset nor a report (see below). Usually, results are obtained by analyzing datasets. In the context of simulation experiments, both the simulated data itself and the results of its analysis are considered results. 
* *Reports.* A report is a PDF document generated to communicate results, whether internally (as a progress report) or externally (as a manuscript).

**Code artifacts:**

* *Import code.* Import code is any code that either downloads data artifacts from the web (usually datasets or results) or processes these data artifacts into analysis-ready format. 
* *Utility code.* Utility code is any code that 
* *Method code.*
* *Analysis code.*
* *Communication code.*


# Organization of projects

The schematic below illustrates the organization of the code and data in the Katsevich Lab.

![](https://github.com/Katsevich-Lab/lab-resources/blob/main/images/lab-organization.png)