## Supported Media Types
* JSON (default)
* XML

The media type is set in the header, e.g. "Accept: application/json". Media type negotiation via file extension (e.g. ".json") is not supported. The API defaults to json if no media type is given, e.g. to test the API with a browser.

## Namespace and versioning
All API calls to the version 3 API start with ``/api/v3/``.

## Query for one or several Articles
The default query format is the ``ids`` parameter, followed by a list of DOIs. These DOIs have to be URL-escaped, e.g. ``%2F`` for ``/``:
``/api/v3/articles?ids=10.1371%2Fjournal.pone.0036240,10.1371%2Fjournal.pbio.0020413``

The query format of the previous API is still supported for single articles:
``/api/v3/articles/info:doi/10.1371%2Fjournal.pone.0036240``

## Additional Parameters

### type=doi|pmid|pmcid|mendeley
The version 3 API supports queries for DOI, PubMed ID, PubMed Central ID and Mendeley UUID. The default ``doi`` is used if no type is given in the query. 
``/api/v3/articles?ids=10.1371%2Fjournal.pone.0036240,10.1371%2Fjournal.pbio.0020413&type=doi``

You can also use the old query format:
``/api/v3/articles/info:pmid/22590526``

### info=summary|detail
With the **summary** parameter no source information or metrics are provided, only article metadata such as DOI, PubMed ID, title or publication date. Example response:
``{
  "article":
    {
      "doi": "10.1371/journal.pbio.0000001",
      "mendeley": null,
      "pmcid": "212687",
      "pmid": "14551903",
      "publication_date": "2003-10-13T07:00:00Z",
      "title": "A Functional Analysis of the Spacer of V(D)J Recombination Signal Sequences",
      "url": null
    }
}``

With the **detail** parameter all historical data and all raw data sent by the source are provided.
``/api/v3/articles?ids=10.1371%2Fjournal.pone.0036240,10.1371%2Fjournal.pbio.0020413&info=detail``

### days=x or months=x
With either of these parameters, the metrics are provided for a timepoint a given number of days or months after publiation. The response format is the same as the default response.
``/api/v3/articles?ids=10.1371%2Fjournal.pone.0036240,10.1371%2Fjournal.pbio.0020413&days=30``

## Search
Search is not supported by the v3 API, users have to provide specific identifiers.

## Date and Time Format
All dates and times are in ISO 8601, e.g. ``2003-10-13T07:00:00Z``