# Data

At the highest level, data artifacts are organized by the paper that produced them, whether written by us or by others.

## Data artifacts from our projects 

Each project has a name, e.g. "sceptre", and a directory of the same name containing all the data artifacts produced over the course of that project. The structure of this private directory can vary by project, but one idea is to structure the sub-directories based on date. 

## Data artifacts from external papers

Each external paper has a name, e.g. "schraivogel-2020", and a directory of the same name containing all the data artifacts reported by that paper and possibly reformatted by us. Each such directory is split into "raw" and "processed" subdirectories, according to the status of the files they contain. The raw directory is a dump of all the raw data artifacts attached to this paper. One way to organize it is by source. For example, the schraivogel-2020 [raw directory](https://www.dropbox.com/sh/pn2iakudqn89jdh/AADqVo5lfFHNVf3_3SGHKCyQa?dl=0) consists of three subdirectories corresponding to files downloaded from GEO, the authors' FTP directory, and the supplementary materials of the paper. The processed subdirectory is split into "datasets" and "results", corresponding to the type of data artifact. Note that some papers, i.e. computational ones, might have results but no datasets. The datasets subdirectory should contain distinct files (and/or distinct directories) for the distinct datasets reported in that paper.

See the [data/external](https://github.com/Katsevich-Lab/lab-resources/tree/main/sample-dir-structure-local/data/external) folder in the sample directory structure for an example of how these directories may be organized.

## Paths to data artifacts

Each lab member may have data on a laptop (local) and has an individual account on PARCC Betty (remote). Active shared lab data on Betty are under `/vast/projects/ekatsevi/wharton/data/projects/` and `/vast/projects/ekatsevi/wharton/data/external/`; not every historical or externally downloadable dataset is necessarily present. Lab members can organize their local machines as they wish; the [sample directory structure](https://github.com/Katsevich-Lab/lab-resources/tree/main/sample-dir-structure-local) is for inspiration, not a statement that every sample directory exists on Betty. To keep code portable, paths to the relevant data directories should be available through `.research_config` ([laptop setup](https://github.com/Katsevich-Lab/lab-resources/wiki/Create-a-local-config-file)). On Betty, link your `~/.research_config` to the lab's shared copy in `/vast/projects/ekatsevi/wharton/config/`. Access to the directories themselves is governed by project and dataset permissions.

# Code

Code artifacts are organized into Github repositories of the following kinds:

* Method repository (one per method). This repository contains the R package implementing the corresponding method. The repository's name is the same as the name of the method.
* Utility repository (one per utility). This repository contains the R package implementing the corresponding utility. The repository's name is the same as the name of the utility.
* Project repository (one per project). This repository contains all private analysis and communication scripts for the corresponding project. The repository's name is [project name]-project.
* Manuscript repository (one per project). This repository contains all public analysis and communication scripts for the corresponding project. The repository's name is [project name]-manuscript.
* Import repository (one per external paper). This repository contains the scripts to download and process the data artifacts from the corresponding internal paper. The repository's name is import-[paper name].

Note that repositories can be created either under lab members' personal Github accounts or under the Katsevich-Lab Github account. The former is a good default option for maximum flexibility. On local machines, each Github repository exists as a directory with the same name. Lab members can organize these directories how they wish. One idea is simply to use a flat structure; see [code/](https://github.com/Katsevich-Lab/lab-resources/tree/main/sample-dir-structure-local/code) in the sample directory structure.
