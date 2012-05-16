### Number of Citations
* CrossRef
* PubMed
* Scopus

### Blog Coverage
* Postgenomic
* Bloglines
* Nature Blogs
* Research Blogging

### Social Bookmarking Sites
* CiteULike
* Connotea

## Creating a new source
Basically, each of the APIs that the ALM application is calling will be defined as a "source". The source stores the data it collects into MySQL with YAML. The ALM application provides a number of services to each source to help it get what it needs. Note the samples provided:

    http://code.google.com/p/alt-metrics/source/browse/#svn%2Ftags%2F1.4%2Fapp%2Fmodels%2Fsources

Once a source is defined and the file passed into the sources folder. Visit the ALM application and you'll be able to configure it for use.