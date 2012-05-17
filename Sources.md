### Number of Citations
* [CrossRef](https://github.com/articlemetrics/alm/wiki/CrossRef)
* [PubMed](https://github.com/articlemetrics/alm/wiki/PubMed)
* [Scopus](https://github.com/articlemetrics/alm/wiki/Scopus)

### Blog Coverage
* Postgenomic
* Bloglines
* Nature Blogs
* Research Blogging

### Social Bookmarking Sites
* [CiteULike](https://github.com/articlemetrics/alm/wiki/CiteULike)
* [Connotea](https://github.com/articlemetrics/alm/wiki/Connotea)

## Creating a new source
Basically, each of the APIs that the ALM application is calling will be defined as a "source". The source stores the data it collects into MySQL with YAML. The ALM application provides a number of services to each source to help it get what it needs. Note the samples provided at [http://github.com/articlemetrics/alm/tree/master/app/models/sources](http://github.com/articlemetrics/alm/tree/master/app/models/sources)

Once a source is defined and the file passed into the sources folder. Visit the ALM application and you'll be able to configure it for use.