This page lists the most common errors in the error log of the ALM application.

### Mendeley has exceeded maximum failed queries. Disabling the source.

A source will be temporarily disabled when there are too many errors. When this happens depends on two settings in the source configuration:

- maximum number of failed queries allowed before being disabled (default 200)
- maximum number of failed queries allowed in a time interval (default 86400 sec)

### [409] Conflict while requesting "http://localhost:5984/alm/facebook:10.3402%2Fjchimp.v2i4.20150"

CouchDB can't be updated because the _rev for the document provided by the ALM application doesn't match the most recent _rev in CouchDB. 