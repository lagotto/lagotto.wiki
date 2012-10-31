Version 3 of the API was released October 30, 2012 (ALM 2.3). The old [[API v2]] is still available, and will be supported at least until the end of 2012.

## Base URL
All API calls to the version 3 API start with ``/api/v3/articles``. 

## Supported Media Types
* JSON (default)
* XML

The media type is set in the header, e.g. "Accept: application/json". Media type negotiation via file extension (e.g. ".json") is not supported. The API defaults to json if no media type is given, e.g. to test the API with a browser.

## Query for one or several Articles
The default query format is the ``ids`` parameter, followed by a list of DOIs. These DOIs have to be URL-escaped, e.g. ``%2F`` for ``/``:
``/api/v3/articles?ids=10.1371%2Fjournal.pone.0036240,10.1371%2Fjournal.pbio.0020413``

Queries for up to 100 articles at a time are supported.

The query format of the previous API is still supported for single articles:
``/api/v3/articles/info:doi/10.1371%2Fjournal.pone.0036240``

## Additional Parameters

### type=doi|pmid|pmcid|mendeley
The version 3 API supports queries for DOI, PubMed ID, PubMed Central ID and Mendeley UUID. The default ``doi`` is used if no type is given in the query. 
``/api/v3/articles?ids=10.1371%2Fjournal.pone.0036240,10.1371%2Fjournal.pbio.0020413&type=doi``

You can also use the old query format:
``/api/v3/articles/info:pmid/22590526``

### info=summary|detail
With the **summary** parameter no source information or metrics are provided, only article metadata such as DOI, PubMed ID, title or publication date. 

With the **detail** parameter all historical data and all raw data sent by the source are provided.
``/api/v3/articles?ids=10.1371%2Fjournal.pone.0036240,10.1371%2Fjournal.pbio.0020413&info=detail``

### days=x or months=x
With either of these parameters, the metrics are provided for a timepoint a given number of days or months after publiation. The response format is the same as the default response.
``/api/v3/articles?ids=10.1371%2Fjournal.pone.0036240,10.1371%2Fjournal.pbio.0020413&days=30``

## Search
Search is not supported by the v3 API, users have to provide specific identifiers.

## Date and Time Format
All dates and times are in ISO 8601, e.g. ``2003-10-13T07:00:00Z``

## Null
The version 3 API returns ``null`` if no query was made, and ``0`` if the external API returns 0 events.

## Sources
All sources return metrics in the same format
    ``"source": { "events_url": null, "metrics": { "citations": null, "comments": null, "groups": null, "html": null, "likes": null, "pdf": null, "shares": null, "total": 0 }, "name": "bloglines", "update_date": "2009-04-02T23:25:32Z" }``