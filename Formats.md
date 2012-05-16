## ALM's RESTful API
RESTful API URLs generally correspond to HTML URLs; you can usually just add ".xml" or ".json" to the HTML (unsuffixed) URL and perform a GET request. Both XML and JSON formats are provided (CSV is also supported for the article index), though attribute arrangement might be different between formats (and might differ from the information included in the HTML presentation generated without the format suffix).

All ".json" requests can be made with JSONP support by including a querystring "callback" parameter; the result will be wrapped in a Javascript function call to that parameter's value, for ease of handling on the client side. For example:

`/articles/10.1371/bogus.json` would return something like this:

`{"article": {"doi": "10.1371/bogus", "pub_med": null, "pub_med_central": null, "updated_at": "2009-01-04T13:59:27-08:00", "citations_count": 0}}`

`/articles/10.1371/bogus.json?callback=x would return something like:`

`x({"article": {"doi": "10.1371/bogus", "pub_med": null, "pub_med_central": null, "updated_at": "2009-01-04T13:59:27-08:00", "citations_count": 0}});`

In XML requests, null values are returned as empty strings; in JSON requests, they're Javascript nulls.

Some requests aren't intended for high-volume use; they haven't been optimized and can currently take several seconds to execute.

In the examples, spaces have been removed for readability.

## Collections of articles
Retreive an array of all articles, each of which has the following attributes:

* title: title of the article
* updated_at: when the article was last updated from any source
* pub_med: the article's PubMed ID
* pub_med_central: the article's PubMedCentral ID
* doi: the article's DOI, without prefix
* published: when the article was published
* citations_count: the total number of citations from all sources for this article