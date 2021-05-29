Code artifacts are classified by type, format, and visibility.

**Type.** The five types of code artifacts are "import", "method", "analysis", "writeup", and "utility".  Import code is any code that downloads raw data artifacts from the web and processes them into an analysis-ready format. Method code is general code that inputs a dataset and outputs a result. Analysis code is any project-specific code operating on specific processed data artifacts and outputting results. Writeup code is any project-specific code operating on results and outputting a writeup (i.e. a PDF). Note that the writeup itself and any separately-generated figures or tables are considered writeup code as well, as opposed to data artifacts. Utility code is any code that is useful across projects or datasets, and is therefore not associated with a specific project or dataset.

**Format.** The two formats of code artifacts are "package" and "script".

**Visibility.** The visibility of a code artifact can either be private or public. Private code artifacts are for internal use only (e.g. analysis code used to produce interim results) while public code artifacts are made publicly available (e.g. analysis code accompanying the release of a manuscript).

Here are some examples of code artifacts we commonly work with:

Code artifact | Type | Format | Visibility
:---|:---|:---|:---
Raw expression matrix | dataset | external | raw

