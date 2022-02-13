Aside from their [types](https://github.com/Katsevich-Lab/lab-resources/wiki/Organization#types-of-data-and-code-artifacts), code artifacts are also classified by scope, format, and visibility. Note that all code artifacts we keep track of have internal origin. While we use external code as well, there is no need for us to keep track of it within our system.

**Scope.** The scope of a code artifact refers to the organizational units (i.e. papers) it is relevant to. A code artifact can have project-specific scope (analysis and communication code), external paper-specific scope (import code), and general scope (methods and utilities). 

**Format.** The two formats of code artifacts are "package" and "script". Packages usually refer to R packages, while scripts include R, bash, and Nextflow scripts.

**Visibility.** The visibility of a code artifact can either be private or public. Private code artifacts are for internal use only (e.g. analysis code used to produce interim results) while public code artifacts are made publicly available (e.g. analysis code accompanying the release of a manuscript).

Here are some examples of code artifacts we commonly work with:

Code artifact | Type | Scope | Format | Visibility
:---|:---|:---|:---|:---
Code to download raw datasets or results | import | external paper | script | public
Code to process raw datasets or results | import | external paper | script | public
Code to analyze a specific dataset | analysis | project | script | private or public
Code to perform a simulation study | analysis | project | script | private or public
R package for an analysis method we propose | method | general | package | public
An R package to help input and store large datasets | utility | general | package | public
An R package to help run numerical simulations | utility | general | package | public
An R Markdown script producing a progress report | communication | project | script | private
A LaTeX document producing a manuscript | communication | project | script | public