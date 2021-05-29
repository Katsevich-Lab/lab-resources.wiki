At the highest level, data artifacts are organized by the paper that produced them, whether written by us or by others.

# Data artifacts from our projects 

Each project has a name, e.g. "sceptre", and a directory of the same name containing all the data artifacts produced over the course of that project. Underneath each such directory are two directories called "private" and "public" corresponding to the visibility of the files they contain. The structure of the private directory can vary by project, but one idea is to structure the sub-directories based on date. The public directory should be more structured, with one sub-folder corresponding to each bioRxiv paper version. Note that the public directories should be kept private until they are finalized, at which point they should be made public (as opposed to the private directories, which will always remain private).

See the [data/projects](https://github.com/Katsevich-Lab/lab-resources/tree/main/sample-dir-structure/data/projects) folder of the sample directory structure for an example of how these directories may be organized.

# Data artifacts from external papers

Each external paper has a name, e.g. "schraivogel-2020", and a directory of the same name containing all the data artifacts reported by that paper and possibly reformatted by us. Each such directory is split into "raw" and "processed" subdirectories, according to the status of the files they contain. The raw directory is a dump of all the raw data artifacts attached to this paper. One way to organize it is by source. For example, the schraivogel-2020 [raw directory](https://upenn.app.box.com/folder/138204387217) consists of three subdirectories corresponding to files downloaded from GEO, the authors' FTP directory, and the supplementary materials of the paper. The processed subdirectory is split into "datasets" and "results", corresponding to the type of data artifact. Note that some papers, i.e. computational ones, might have results but no datasets. The datasets subdirectory should contain distinct files (and/or distinct directories) for the distinct datasets reported in that paper.

See the [data/external](https://github.com/Katsevich-Lab/lab-resources/tree/main/sample-dir-structure/data/external) folder in the sample directory structure for an example of how these directories may be organized.

# Paths to data artifacts

Each lab member has one or more machines that will potentially store data artifacts, as well as a Box account. Lab members can choose to organize the directory structures on their machines and on their Box accounts as they wish, though a [sample directory structure](https://github.com/Katsevich-Lab/lab-resources/tree/main/sample-dir-structure) is provided for inspiration. To facilitate code portability, the paths to each of the top-level directories (one per paper) should be available in a configuration file named ".research_config.R" ([sample](https://github.com/Katsevich-Lab/lab-resources/blob/main/.research_config.R)), placed in the root directory of each machine.