# Code style and readability

Code style should follow the [tidyverse style guide](https://style.tidyverse.org/index.html). Note that the [styler](https://styler.r-lib.org/) R package can automatically style a piece of code, an entire file, or an entire R package. Your code should be liberally commented, and you should use informative variable names.

# DRY (don't repeat yourself)

If you find yourself copying-and-pasting chunks of code and making minor modification to them, there is probably a better way. For example, you can wrap the code you're copying into a function.

# No "magic numbers"

Any specific numbers your code relies on (e.g. target FDR level of 0.1, or 100 Monte Carlo replicates) should be given variable names, defined at the top of your script. Your code should therefore not have these "magic numbers" floating around. 

# Modularity

Break up complex functions into modular pieces, i.e. define the complex function as a composition of simpler helper functions. This way, your code is easier to read, and you can debug the helper functions more easily.

# Portability

Any piece of code your write should be executable on anyone's computer. In particular, hard-coded file paths should reside in [.research_config](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Data-and-Code#paths-to-data-artifacts) files on each machine but nowhere else. You can access paths to data by calling the `.get_config_path()` function in [.Rprofile](https://github.com/Katsevich-Lab/lab-resources/blob/main/sample-dir-structure-local/.Rprofile).

# R packages should pass `R CMD check`

Run the check via `devtools::check()`; see [Automated checking chapter of the R Packages book](https://r-pkgs.org/r-cmd-check.html).

# Scripts

While the double colons `::` are required for R packages, they are also useful for avoiding namespace collisions in our scripts. Therefore, no packages except `tidyverse` should be loaded via `library()` in our scripts; instead invoke their functions using the double colons `::`. For example, to call the `pst` function from the `sn` package, use `sn::pst()`. Functions from `tidyverse` can be called as usual, without the double colons.

Consider using Nextflow rather than bash scripts. Analysis code consists of separate R files, which we must glue together into a pipeline. Bash scripts are one way to do this, but Nextflow scripts often are easier to write and maintain for this purpose. An advantage to Nextflow is that it is portable: a single Nextflow script can run on a laptop, a cluster without a scheduler, and a cluster with a scheduler. *What standards for bash scripts would roughly approximate some of the built-in Nextflow features?*

# Reproducibility

Data analysis should be done by writing scripts and then executing those scripts on data. While pieces of the script can be run manually during development, run the entire script on the data when the time comes to actually produce a result. If an analysis consists of multiple script, make sure that any change to a script is propagated forward to the rest of the analysis, i.e. avoid using "stale" intermediate results files. Pipeline-building tools like Nextflow facilitate this.

In general, strive to rely as little as possible on manual operations (e.g. moving files around by pointing-and-clicking, creating folders manually, downloading files manually, etc.), instead carrying out such operations programmatically. 

# Collaboration

## Pull requests 

Each Github repository has an owner, but lab members can contribute to repositories they do not own via pull request. Pull requests should be small and relatively frequent in order to avoid merging issues. When making a pull request, contributors must demonstrate that the code they added works. For packages, this involves writing unit tests to cover any added functionality as well as running `R CMD check`. For scripts, this involves demonstrating the script produces the correct output given a set of inputs. *How exactly to do this?* The repository owner is responsible for reviewing the pull request code and verifying that it works based on the provided tests.