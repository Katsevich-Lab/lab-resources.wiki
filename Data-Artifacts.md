Aside from their [types](https://github.com/Katsevich-Lab/lab-resources/wiki/Organization#types-of-data-and-code-artifacts), data artifacts are also classified by origin, status, and visibility.

**Origin.** Data artifacts can have either external or internal origin. A data artifact (whether a dataset or a result) is said to have external origin if it was produced outside the lab and potentially reformatted by us.  A data artifact is said to have internal origin if it includes any nontrivial analysis (anything besides reformatting) done by us. 

**Status.** The status of a data artifact---a categorization applying only to external artifacts---is either raw or processed. Raw data artifacts are those that have been downloaded directly from the web. Processed data artifacts are those with any changes made by us.

Identifying the classifications of a data artifact helps determine where it belongs. Here are some examples of data artifacts we commonly work with:

Data artifact | Type | Origin | Status 
:---|:---|:---|:---
Raw expression matrix | dataset | external | raw 
Expression matrix we converted to an analysis-ready format | dataset | external | processed 
Supplementary table from external paper | result | external | raw 
Supplementary table from external paper that we converted from Excel to tsv | result | external | processed 
Summary statistics we computed on a real dataset during the research phase of a project | result | internal | -- 
Results (e.g. p-values) we obtained by applying a method to a real dataset, which we reported in a manuscript | result | internal | -- 
Simulated dataset we created during the research phase of a project | result | internal | -- 
Results of applying a method to the simulated data, which we created during the research phase of a project | result | internal | -- 
Simulated dataset we reported in a manuscript | result | internal | -- 
Results of applying a method to the simulated data, which we reported in a manuscript | result | internal | -- 
A figure generated for a progress report | figure | internal | --
A figure generated for a manuscript | figure | internal | -- 
A compiled progress report PDF | writeup | internal | -- 
A compiled manuscript | writeup | internal | -- 