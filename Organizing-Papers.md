We use Mendeley to organize papers and create LaTeX bibliography files. Mendeley is both a cloud service (like Github or Box) and a Desktop app. 

# Desktop interface

The interface has several key components. In the middle pane, papers are listed by author, title, publication year, and journal. The full bibliographic details are listed in the pane at the right. The pane in the bottom left shows a list of *tags*; more on these below. 

![](https://github.com/Katsevich-Lab/lab-resources/blob/main/images/Mendeley.png)

# Importing papers

The best way to import a paper into Mendeley is by dragging-and-dropping a PDF into the desktop app. Mendeley will then automatically scrape the bibliographic information from the PDF and populate the corresponding fields. Sometimes it makes small mistakes that can be easily fixed by hand. Another way of importing references into Mendeley is by directly importing a .bib file.

# Organizing papers

The best way to organize papers in Mendeley is through *tags*, short keywords relevant to the paper. Each paper can be associated with multiple tags. In the example above, Rob Tibshirani's lasso paper is tagged with "Lasso", "canonical", and "high-dimensional regression". I recommend you assign tags to papers immediately upon importing them to Mendeley. Tags can then be used to search for papers. For example, clicking on "high-dimensional regression" in the bottom left pane brings up all the papers relevant to that tag, as shown above. All papers containing two or more tags can also be searched for by command-clicking each desired tag. 

# Storing paper PDFs

As PDFs can be searched for and read directly through Mendeley, there is no need to actually keep track of the PDF files. Nevertheless, it's good to have a folder on your computer containing all these PDFs in an organized fashion. Luckily, Mendeley can do this for you through the "File Organizer" feature, which you can access through the "Preferences" menu. Check "Organize my files" and specify a path for Mendeley to store all the PDFs. You can see what this looks like under [papers/](https://github.com/Katsevich-Lab/lab-resources/tree/main/sample-dir-structure/papers) in the sample directory structure.

# Creating bibliography files

Mendeley can automatically create LaTeX bibliography files, obviating the need to ever edit these files directly. To enable this feature, go to "Preferences" and this time click "BibTeX". In the resulting menu, click "Enable BibTeX syncing." 

To facilitate sharing bibliographies for papers we write, each paper will have a corresponding Mendeley group under the same name. 