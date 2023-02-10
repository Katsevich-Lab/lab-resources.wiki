# Data

At the highest level, data artifacts are organized by the paper that produced them, whether written by us or by others.

## Data artifacts from our projects 

Each project has a name, e.g. "sceptre", and a directory of the same name containing all the data artifacts produced over the course of that project. Underneath each such directory are two directories called "private" and "public" corresponding to the visibility of the files they contain. The structure of the private directory can vary by project, but one idea is to structure the sub-directories based on date. The public directory should be more structured, with one sub-folder corresponding to each bioRxiv paper version. Note that the public directories should be kept private until they are finalized, at which point they should be made public (as opposed to the private directories, which will always remain private).

See the [data/projects](https://github.com/Katsevich-Lab/lab-resources/tree/main/sample-dir-structure-local/data/projects) folder of the sample directory structure for an example of how these directories may be organized.

## Data artifacts from external papers

Each external paper has a name, e.g. "schraivogel-2020", and a directory of the same name containing all the data artifacts reported by that paper and possibly reformatted by us. Each such directory is split into "raw" and "processed" subdirectories, according to the status of the files they contain. The raw directory is a dump of all the raw data artifacts attached to this paper. One way to organize it is by source. For example, the schraivogel-2020 [raw directory](https://www.dropbox.com/sh/pn2iakudqn89jdh/AADqVo5lfFHNVf3_3SGHKCyQa?dl=0) consists of three subdirectories corresponding to files downloaded from GEO, the authors' FTP directory, and the supplementary materials of the paper. The processed subdirectory is split into "datasets" and "results", corresponding to the type of data artifact. Note that some papers, i.e. computational ones, might have results but no datasets. The datasets subdirectory should contain distinct files (and/or distinct directories) for the distinct datasets reported in that paper.

See the [data/external](https://github.com/Katsevich-Lab/lab-resources/tree/main/sample-dir-structure-local/data/external) folder in the sample directory structure for an example of how these directories may be organized.

## Paths to data artifacts

Each lab member has a laptop (local) that will potentially store data artifacts, as well as an HPCC account (remote). Lab members can choose to organize the directory structures on their local machines, though a [sample directory structure](https://github.com/Katsevich-Lab/lab-resources/tree/main/sample-dir-structure-local) is provided for inspiration. It is recommended that the directory structures on HPCC and your local machines mirror each other to the extent possible; note that the sample directory structure linked above is the structure used on HPCC. To facilitate code portability, the local and remote paths to each of the top-level directories (one per paper) should be available in a configuration file named ".research_config" ([sample](https://github.com/Katsevich-Lab/lab-resources/blob/main/sample-dir-structure-local/.research_config)), placed in the root directory of each local machine. Note that names like "LOCAL_GASPERINI_2019_DATA_DIR" should be exactly as they appear in the sample config file linked above.

# Code

Code artifacts are organized into Github repositories of the following kinds:

* Method repository (one per method). This repository contains the R package implementing the corresponding method. The repository's name is the same as the name of the method.
* Utility repository (one per utility). This repository contains the R package implementing the corresponding utility. The repository's name is the same as the name of the utility.
* Project repository (one per project). This repository contains all private analysis and communication scripts for the corresponding project. The repository's name is [project name]-project.
* Manuscript repository (one per project). This repository contains all public analysis and communication scripts for the corresponding project. The repository's name is [project name]-manuscript.
* Import repository (one per external paper). This repository contains the scripts to download and process the data artifacts from the corresponding internal paper. The repository's name is import-[paper name].

Note that repositories can be created either under lab members' personal Github accounts or under the Katsevich-Lab Github account. The former is a good default option for maximum flexibility. On local machines, each Github repository exists as a directory with the same name. Lab members can organize these directories how they wish. One idea is simply to use a flat structure; see [code/](https://github.com/Katsevich-Lab/lab-resources/tree/main/sample-dir-structure-local/code) in the sample directory structure.