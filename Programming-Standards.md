# Standards for packages

All packages should pass `R CMD check` (usually run via `devtools::check()`); see [Automated checking chapter of the R Packages book](https://r-pkgs.org/r-cmd-check.html). *Should continuous integration be mandatory?*

# Standards for scripts

While the double colons `::` are required for R packages, they are also useful for avoiding namespace collisions in our scripts. Therefore, no packages except `tidyverse` should be loaded via `library()`; instead invoke their functions using the double colons `::`. For example, to call the `pst` function from the `sn` package, use `sn::pst()`.

*Implement standards for pull requests.* The lab uses Github to collaborate on both package code and script code. If I make a pull request to someone else’s package code, I should write a unit test to demonstrate that the function I have added/modified works properly. Similarly, if I make a pull request to someone else’s script code, I should demonstrate that my script produces the correct output given a set of inputs. I can do this by running the script on my machine, pushing all outputted data artifacts to Box, and telling the repository maintainer where the outputted scripts are located on Box. This allows the repository maintainer to examine the outputted data artifacts and verify their correctness before accepting the pull request. A key to this workflow is (3), using config files to ensure portability across users.

*Consider using Nextflow rather than bash scripts.* Analysis code consists of separate R files, which we must glue together into a pipeline. Bash scripts are one way to do this, but Nextflow scripts often are easier to write and maintain for this purpose. An advantage to Nextflow is that it is portable: a single Nextflow script can run on a laptop, a cluster without a scheduler, and a cluster with a scheduler.