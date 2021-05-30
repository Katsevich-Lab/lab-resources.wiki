Welcome to the Katsevich Lab! This document will eventually become a comprehensive guide to how we manage everything from communication and computation to data and code. It is currently under construction and would benefit from your input! Below are the mission of the lab, the principles guiding the lab's structures and processes, as well as the primary tools we use to keep track of everything.

## Mission
The mission of the Katsevich Lab is to unravel the regulatory wiring of the human genome, with the ultimate goal of understanding the molecular basis of human diseases. To this end, we develop novel statistical methodologies to analyze the data produced by cutting-edge single cell genomics assays, such as single cell CRISPR screens and single cell multi-omics data. We back these methods with statistical theory and implement them in high-quality softwares aimed at biologists. We engage with both the statistics and biology communities by publishing papers in journals from both of these fields.

## Principles
**Reproducibility.** We hold ourselves to a high standard of reproducibility, for our own sake and for the sake of the scientific community. Each manuscript we write is accompanied by a set of scripts that can reproduce all the results and figures we report. We strive to automate as many of our processes as possible and to minimize manual and therefore non-reproducible operations. 

**Organization.** Our work requires we keep track of very many intertwined artifacts: code, papers, data, write-ups, figures, etc. While it's tempting to use ad hoc strategies for managing these artifacts, we instead use organized structures and processes to this end. Each artifact---whether created by us or by others---has a specific place to live and each task we carry out has a specific process guiding it.

**Portability.** Our code needs to be run across many machines. We ourselves work sometimes on our laptops and sometimes on one or more computer clusters available to us. Other people run our code on their own machines, either to reproduce our results or to apply our methods to their data. We therefore must always keep portability in mind, e.g. by avoiding absolute file paths or by testing our code on multiple machines.

**Centralization.** Because our code and data live in multiple places, it's important to make sure these artifacts remain synchronized. To this end, each artifact we work with has a central location in the cloud. Data is synchronized to the Katsevich Lab Box, code is synchronized to Github (either the Katsevich Lab Github or lab members' individual accounts), and papers are synchronized to the Katsevich Lab Mendeley.

**Scalability.** Genomics data are growing increasingly large, as is the computational cost of analyzing them. We are mindful of these computational challenges and strive to develop efficient software and data structures. For example, we work with sparse and/or out-of-memory representations of our data and employ high performance parallel computing paradigms for computation. 

## Tools

**Communication.** [Slack](http://katsevichlab.slack.com/) is used for all lab communications. In addition to supporting direct messaging between lab members, this workspace has channels for each research project as well as general channels for things like computing and literature. Email only should be used for communications with people outside the lab.

**Data.** All data artifacts relevant to our research (datasets and results, created by us or by others, raw or processed, private or public) is synchronized to Gene's UPenn Box.  It has unlimited storage but lab members can use it with only a basic Box account. 

**Code.** All code is version-controlled and pushed to Github. The lab member leading each project creates a Github repository for the project under their own account, with other lab members potentially contributing either directly or via pull request. Computational lab resources, like code to download and process datasets, are housed at the Katsevich Lab [Github repository](https://github.com/Katsevich-Lab).

**Papers.** Papers (written by others) are organized under the Katsevich Lab [Mendeley group](https://www.mendeley.com/reference-manager/library/groups/private/9c193b1c-f83e-3657-849e-aa9a7c054701/all-references/). Each paper is tagged with a set of relevant topics, as well as the names of any lab members that paper is directly relevant to. Lab members should feel free to add papers to the group Mendeley.

## Acknowledgments

A huge thank you to everyone who helped contribute to setting up this infrastructure. Special thanks to Hugh MacMullan from the Wharton Research Computing team and to Tim Barry from the lab!

