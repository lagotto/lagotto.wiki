## Supported Media Types
* JSON (default)
* XML

The media type is set in the header, e.g. "Accept: application/json". Media type negotiation via file extension (e.g. ".json") is not supported. The API defaults to json if no media type is given, e.g. to test the API with a browser

## Namespace and versioning
The current API is at version 3. All API calls start with ``/api/v3/``.

## Query for one or several Articles

the default query


## Query by different id

## Additional Parameters

### info=summary|detail
With the **summary** parameter no source information or metrics are provided, only article metadata such as DOI, PubMed ID, title or publication date.

With the **detail** parameter all historical data and all raw data sent by the source are provided.

### days=x or months=x
With either of these parameters, the metrics are provided for a timepoint a given number of days or months after publiation. The response format is the same as the default response.