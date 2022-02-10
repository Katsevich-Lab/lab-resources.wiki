The main [organizational units](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Data-and-Code) are *projects*, which (hopefully) lead to manuscripts. Each of our projects/manuscripts, in turn, engages with the data and/or results reported by several externally-written papers. See the "Organization" panel in the schematic below. In the context of each project, we work with [*code artifacts*](https://github.com/Katsevich-Lab/lab-resources/wiki/Code-Artifacts) (pieces of code, whether in R, bash, LaTeX, or something else) and [*data artifacts*](https://github.com/Katsevich-Lab/lab-resources/wiki/Data-Artifacts) (any files output by a biological experiment or code artifact). These code and data artifacts have specific relationships to each other and to the internal and external papers; see the "Workflow" panel in the schematic below. Code and data artifacts are [synced](https://github.com/Katsevich-Lab/lab-resources/wiki/Synchronizing-Data-and-Code) to cloud locations on Github and HPCC, respectively; see the "Synchronization" panel in the schematic below. The two exceptions to this are figures and writeups, which while technically are data artifacts (they are output by code artifacts), are more convenient to store on GitHub together with the code. 

# Types of data and code artifacts

**Data artifacts:**

* *Datasets.* A dataset is any representation of the data produced by a biological experiment (e.g. a gene-by-cell expression matrix). Note that this category includes real datasets only and therefore excludes simulated data.
* *Results.* A result is any data artifact that is not a dataset, a figure, or a writeup (see below). Usually, results are obtained by analyzing datasets. In the context of simulation experiments, both the simulated data itself and the results of its analysis are considered results.
* *Figures.* A figure results from processing results into a form that can be directly inserted into a writeup.
* *Writeups.* A writeup is a document communicating results, whether internally (as a progress report) or externally (as a manuscript).

**Code artifacts:**

* *Utility code.* Utility code is any code that is useful across projects or datasets, and is therefore not associated with a specific project or dataset.
* *Method code.* Method code is general code that inputs a dataset and outputs a result, intended for use both internally and externally.
* *Import code.* Import code is any code that either downloads data artifacts from the web (usually datasets or results) or processes these data artifacts into analysis-ready format. 
* *Analysis code.* Analysis code is any project-specific code operating on specific processed data artifacts and outputting results.
* *Communication code.* Communication code is any project-specific code operating on results and outputting figures or operating on figures and outputting a writeup.

# Schematic

![](https://github.com/Katsevich-Lab/lab-resources/blob/main/images/lab-organization.png)