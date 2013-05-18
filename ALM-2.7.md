ALM 2.7 was released on May 16, 2013. The development work focused on adding Javascript libraries that talk to the ALM API and can be embedded in other web sites.

### Javascript single article visualizations

We added visualizations for single articles using the d3.js library, including time-based visualizations by day, month and year. We have created a new [Github repository](https://github.com/articlemetrics/almviz) that will hold all future work on Javascript libraries talking to the ALM API. To make these visualizations easier we made two changes to the [v3 ALM API](API):

* added signposts (views, shares, bookmarks, citations) as summary information
* added metrics by day, month and year for every source

### Other Changes

We have made it easier to install the ALM application by adding and testing support for Amazon AWS via Vagrant. We added rake tasks to seed or delete articles, and to delete resolved errors and old API requests. Many small bugs were fixed and the ALM application was updated to use the latest Rails version (3.2.13).