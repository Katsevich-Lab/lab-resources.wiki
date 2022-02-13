Aside from their [types](https://github.com/Katsevich-Lab/lab-resources/wiki/Organization#types-of-data-and-code-artifacts), data artifacts are also classified by origin, status, and visibility.

**Origin.** Data artifacts can have either external or internal origin. A data artifact (whether a dataset or a result) is said to have external origin if it was produced outside the lab and potentially reformatted by us.  A data artifact is said to have internal origin if it includes any nontrivial analysis (anything besides reformatting) done by us. 

**Status.** The status of a data artifact---a categorization applying only to external artifacts---is either raw or processed. Raw data artifacts are those that have been downloaded directly from the web. Processed data artifacts are those with any changes made by us.

**Visibility.** The visibility of a data artifact can either be private or public. Private data artifacts are for internal use only (e.g. interim analysis results) while public data artifacts are made publicly available (e.g. analysis results accompanying the release of a manuscript).

Identifying the classifications of a data artifact helps determine where it belongs. Here are some examples of data artifacts we commonly work with:

Data artifact | Type | Origin | Status | Visibility
:---|:---|:---|:---|:---
Raw expression matrix | dataset | external | raw | public
Expression matrix we converted to an analysis-ready format | dataset | external | processed | public
Supplementary table from external paper | result | external | raw | public
Supplementary table from external paper that we converted from Excel to tsv | result | external | processed | public
Summary statistics we computed on a real dataset during the research phase of a project | result | internal | -- | private
Results (e.g. p-values) we obtained by applying a method to a real dataset, which we reported in a manuscript | result | internal | -- | public
Simulated dataset we created during the research phase of a project | result | internal | -- | private
Results of applying a method to the simulated data, which we created during the research phase of a project | result | internal | -- | private
Simulated dataset we reported in a manuscript | result | internal | -- | public
Results of applying a method to the simulated data, which we reported in a manuscript | result | internal | -- | public
A figure generated for a progress report | figure | internal | -- | private
A figure generated for a manuscript | figure | internal | -- | public
A compiled progress report PDF | writeup | internal | -- | private
A compiled manuscript | writeup | internal | -- | public