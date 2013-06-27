This page lists the most common errors in the error log of the ALM application.

### [SOURCE] has exceeded maximum failed queries. Disabling the source.

A source will be temporarily disabled when there are too many errors. When this happens depends on two settings in the source configuration:

- maximum number of failed queries allowed before being disabled (default 200)
- maximum number of failed queries allowed in a time interval (default 86400 sec)

### [401] Missing API key.

The ALM application uses the ALM API for some visualizations and uses the API key of the first admin user for this. This error means that this key couldn't be found, e.g. because no admin user was set up. 

### [409] Conflict while requesting "http://localhost:5984/alm/facebook:DOI"

CouchDB can't be updated because the _rev for the document provided by the ALM application doesn't match the most recent _rev in CouchDB. 