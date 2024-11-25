# Code style and readability

Code style should follow the [tidyverse style guide](https://style.tidyverse.org/index.html). Note that the [styler](https://styler.r-lib.org/) R package can automatically style a piece of code, an entire file, or an entire R package. Your code should be liberally commented, and you should use informative variable names.

# Include argument names in function calls

R does not force you to include the names of function arguments if you supply them in the correct order, as in the following code:
```
rbinom(3, 1, 0.5)
``` 
Although it is not required, including function argument names improves code readability and reduces the risk of error:
```
rbinom(n = 3, size = 1, prob = 0.5)
```
This point is particularly relevant for function calls with many arguments; many single-argument function calls have self-explanatory arguments whose names need not be included (e.g. `as.matrix()`).

# Use existing functionality rather than re-implementing it

Certain operations are possible to carry out in R by calling an existing function. In such cases, doing so is better than writing your own code to carry out such operations. Indeed, existing functions are usually more thoroughly tested and more efficient than code you would write from scratch. Furthermore, using a built-in function saves you time and makes your code more readable.

# DRY (don't repeat yourself)

If you find yourself copying-and-pasting chunks of code and making minor modification to them, there is probably a better way. For example, you can wrap the code you're copying into a function.

# No "magic numbers"

Any specific numbers your code relies on (e.g. target FDR level of 0.1, or 100 Monte Carlo replicates) should be given variable names, defined at the top of your script. Your code should therefore not have these "magic numbers" floating around. 

# Transparent data manipulation

Data manipulation operations can be somewhat complicated, and are therefore prone to errors. To avoid this, data manipulation code should be as transparent and easy-to-read as possible. To facilitate this, I strongly recommend storing data in [tidy form](https://r4ds.had.co.nz/tidy-data.html) and manipulating it using [`dplyr`](https://r4ds.had.co.nz/transform.html) and [`tidyr`](https://r4ds.had.co.nz/tidy-data.html). For example, [`dplyr` grouped summaries](https://r4ds.had.co.nz/transform.html#grouped-summaries-with-summarise) are much more readable than `apply` operations on matrices. If possible, avoid operations that assume that vector entries or matrix rows or columns are in a certain order. For example, `cbind()` operations on data frames implicitly assume that the rows are in the same order; if they are not, then a mistake will result. Instead, use `left_join()` operations based on a common key that identifies each row.

In certain situations, you might need to use matrices or arrays to store data. Index into these data structures using row and column names (e.g. `results["fdr", "knockoffs"]`) rather than indices (e.g. `results[2,4]`). Then, transform to tidy tibbles prior to manipulations (`reshape2::melt()` is useful for this).

# Vectorization

Leverage the speed and transparency of vectorized operations; see more [here](https://bookdown.org/rdpeng/rprogdatascience/vectorized-operations.html).

# Modularity

Break up complex functions into modular pieces, i.e. define the complex function as a composition of simpler helper functions. This way, your code is easier to read, and you can debug the helper functions more easily.

# Portability

Any piece of code your write should be executable on anyone's computer. In particular, hard-coded file paths should reside in [.research_config](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Data-and-Code#paths-to-data-artifacts) files on each machine but nowhere else. You can access paths to data by calling the `.get_config_path()` function in [.Rprofile](https://github.com/Katsevich-Lab/lab-resources/blob/main/sample-dir-structure-local/.Rprofile).

# R packages should pass `R CMD check`

Run the check via `devtools::check()`; see [Automated checking chapter of the R Packages book](https://r-pkgs.org/r-cmd-check.html).

# Automation and reproducibility

All results should be produced by writing scripts and then executing those scripts in their entirety. While pieces of the script can be run manually during development, run the entire script on the data when the time comes to actually produce a result. If an analysis consists of multiple script, make sure that any change to a script is propagated forward to the rest of the analysis, i.e. avoid using "stale" intermediate results files. Pipeline-building tools like Nextflow facilitate this.

In general, strive to rely as little as possible on manual operations (e.g. moving files around by pointing-and-clicking, creating folders manually, downloading files manually, etc.), instead carrying out such operations programmatically. 

# Managing R package dependencies

R's rich ecosystem of packages is one of its strengths. However, with the increasing number of packages, managing dependencies becomes essential to ensure the reproducibility and reliability of your code. This section provides some best practices and recommended tools for handling package dependencies.

## Namespace conflicts

When you load multiple packages, there is potential for functions with the same name to clash, leading to ambiguity in your code. This is because different packages can have functions that share the same name.

### Using `::` for explicit namespaces

One way to deal with such conflicts is by explicitly specifying the package's namespace when calling the function using the `::` syntax. This ensures that the correct function from the desired package is called. For example, if both packages `A` and `B` have a function named `fun()`, and you want to use the function from package `A`, you can type `A::fun()`.

### `conflicted` package

Another solution is to use the [`conflicted`](https://conflicted.r-lib.org/) package. When loaded, `conflicted` will prevent you from using any function that has a namespace conflict, prompting you to specify which one you want:

```
library(conflicted)
conflict_prefer("fun", "A") # Always use fun from package A
```

## Managing package versions with `renv`

For the sake of reproducibility and easy collaboration, it is essential to track which versions of R packages were used for a given analysis. The [`renv`](https://rstudio.github.io/renv/) package can help by creating isolated, reproducible R environments. Using `renv`, you can snapshot your current package versions, ensuring that others (or yourself in the future) can replicate your environment. Try to keep your dependencies to a minimum. For example, instead of loading the entire tidyverse, load whatever constituent packages you need for your scripts.

# Choosing whether an R source file should be `.R` or `.Rmd`

`.Rmd` files are for generating reports; all other R source files should be `.R` files.

# Factoring code out of loops

Include inside of loops only code that changes across iterations. If code does not change across iterations, then factor it out (i.e. run it prior to starting the loop).