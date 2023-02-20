# General

Code should be easily readable. This includes liberal commenting and transparent variable names. Also, transparent filenames. 

Modularize to avoid repeating code.

Hard-coded file paths should reside in the config files on each machine but nowhere else. 

# Packages

All packages should pass `R CMD check`, usually run via `devtools::check()`. See [Automated checking chapter of the R Packages book](https://r-pkgs.org/r-cmd-check.html). *Should continuous integration be mandatory?*

Each function exported by a package should have a corresponding unit test implemented via `testthat`. 

# Scripts

While the double colons `::` are required for R packages, they are also useful for avoiding namespace collisions in our scripts. Therefore, no packages except `tidyverse` should be loaded via `library()` in our scripts; instead invoke their functions using the double colons `::`. For example, to call the `pst` function from the `sn` package, use `sn::pst()`. Functions from `tidyverse` can be called as usual, without the double colons.

Consider using Nextflow rather than bash scripts. Analysis code consists of separate R files, which we must glue together into a pipeline. Bash scripts are one way to do this, but Nextflow scripts often are easier to write and maintain for this purpose. An advantage to Nextflow is that it is portable: a single Nextflow script can run on a laptop, a cluster without a scheduler, and a cluster with a scheduler. *What standards for bash scripts would roughly approximate some of the built-in Nextflow features?*

# Reproducibility

Data analysis should be done by writing scripts and then executing those scripts on data. While pieces of the script can be run manually during development, run the entire script on the data when the time comes to actually produce a result. If an analysis consists of multiple script, make sure that any change to a script is propagated forward to the rest of the analysis, i.e. avoid using "stale" intermediate results files. Pipeline-building tools like Nextflow facilitate this.

In general, strive to rely as little as possible on manual operations (e.g. moving files around by pointing-and-clicking, creating folders manually, downloading files manually, etc.), instead carrying out such operations programmatically. 

# Collaboration

## Pull requests 

Each Github repository has an owner, but lab members can contribute to repositories they do not own via pull request. Pull requests should be small and relatively frequent in order to avoid merging issues. When making a pull request, contributors must demonstrate that the code they added works. For packages, this involves writing unit tests to cover any added functionality as well as running `R CMD check`. For scripts, this involves demonstrating the script produces the correct output given a set of inputs. *How exactly to do this?* The repository owner is responsible for reviewing the pull request code and verifying that it works based on the provided tests.

## Sharing code and data

Code and data should only be shared via Github or Box. Avoid sending code or data via email or Slack. 