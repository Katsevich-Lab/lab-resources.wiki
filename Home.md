Welcome to the Katsevich Lab! This wiki is a guide to how we manage everything from communication and computation to data and code. It is currently under construction and would benefit from your input! Please let me know if anything needs to be clarified, if anything is missing, and/or if you would like to contribute a section. 

Below are the mission of the lab, the principles guiding the lab's structures and processes, as well as the primary tools we use to keep track of everything.

## Mission
The mission of the Katsevich Lab is to unravel the regulatory wiring of the human genome, with the ultimate goal of understanding the molecular basis of human diseases. To this end, we develop novel statistical methodologies to analyze the data produced by cutting-edge single cell genomics assays, such as single cell CRISPR screens and single cell multi-omics data. We back these methods with statistical theory and implement them in high-quality softwares aimed at biologists. We engage with both the statistics and biology communities by publishing papers in journals from both of these fields.

## Principles
**Reproducibility.** We hold ourselves to a high standard of reproducibility, for our own sake and for the sake of the scientific community. Each manuscript we write is accompanied by a set of scripts that can reproduce all the results and figures we report. We strive to automate as many of our processes as possible and to minimize manual and therefore non-reproducible operations. 

**Organization.** Our work requires we keep track of very many intertwined artifacts: code, papers, data, write-ups, figures, etc. While it's tempting to use ad hoc strategies for managing these artifacts, we instead use organized structures and processes to this end. Each artifact---whether created by us or by others---has a specific place to live and each task we carry out has a specific process guiding it.

**Portability.** Our code needs to be run across many machines. We ourselves work sometimes on our laptops and sometimes on one or more computer clusters available to us. Other people run our code on their own machines, either to reproduce our results or to apply our methods to their data. We therefore must always keep portability in mind, e.g. by avoiding absolute file paths or by testing our code on multiple machines.

**Synchronization.** Because our code and data live in multiple places, it's important to know their authoritative locations. Active shared research data live in the lab's PARCC Betty project storage; code is version-controlled on GitHub (either the Katsevich Lab organization or lab members' individual accounts). Not every archived or externally downloadable dataset is necessarily present on Betty. Papers are organized as described in [Organizing Papers](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Papers).

**Scalability.** Genomics data are growing increasingly large, as is the computational cost of analyzing them. We are mindful of these computational challenges and strive to develop efficient software and data structures. For example, we work with sparse and/or out-of-memory representations of our data and employ high performance parallel computing paradigms for computation. 

## Tools

**Communication.** [Slack](http://katsevichlab.slack.com/) is used for all lab communications. In addition to supporting direct messaging between lab members, this workspace has channels for each research project as well as general channels for things like computing and literature. Email only should be used for communications with people outside the lab.

**Data.** Active shared data and results are organized under `/vast/projects/ekatsevi/wharton/data/` on PARCC Betty. Project results are under `projects/`; imported external datasets are under `external/`. Access depends on your project role. See [Organizing Data and Code](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Data-and-Code).

**Code.** All code is version-controlled and pushed to Github. The lab member leading each project creates a Github repository for the project under their own account, with other lab members potentially contributing either directly or via pull request. Computational lab resources, like code to download and process datasets, are housed at the Katsevich Lab [Github organization](https://github.com/Katsevich-Lab).

**Papers.** Papers (written by others) are organized via [Mendeley](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Papers), which also automatically creates bibliography files. Each project has a corresponding Mendeley group including the relevant lab members.

## Acknowledgments

A huge thank you to Hugh MacMullan from the Wharton Research Computing team and Tim Barry from the lab for helping set up this infrastructure!
