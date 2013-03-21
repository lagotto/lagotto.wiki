Version 3 of the API was released October 30, 2012 (ALM 2.3). The old [[API v2]] is still available, and will be supported at least until May 2013.

## Base URL
All API calls to the version 3 API start with ``/api/v3/articles``. 

## Supported Media Types
* JSON (default)
* XML

The media type is set in the header, e.g. "Accept: application/json". Media type negotiation via file extension (e.g. ".json") is not supported. The API defaults to json if no media type is given, e.g. to test the API with a browser.

## Query for one or several Articles
The default query format is the ``ids`` parameter, followed by a list of DOIs. These DOIs have to be URL-escaped, e.g. ``%2F`` for ``/``:
``/api/v3/articles?ids=10.1371%2Fjournal.pone.0036240,10.1371%2Fjournal.pbio.0020413``

Queries for up to 50 articles at a time are supported.

The query format of the previous API is still supported for single articles:
``/api/v3/articles/info:doi/10.1371%2Fjournal.pone.0036240``

## Additional Parameters

### type=doi|pmid|pmcid|mendeley
The version 3 API supports queries for DOI, PubMed ID, PubMed Central ID and Mendeley UUID. The default ``doi`` is used if no type is given in the query. 
``/api/v3/articles?ids=10.1371%2Fjournal.pone.0036240,10.1371%2Fjournal.pbio.0020413&type=doi``

You can also use the old query format:
``/api/v3/articles/info:pmid/22590526``

### info=summary|detail|event|history
With the **summary** parameter no source information or metrics are provided, only article metadata such as DOI, PubMed ID, title or publication date. 

With the **detail** parameter all historical data and all raw data sent by the source are provided.
``/api/v3/articles?ids=10.1371%2Fjournal.pone.0036240,10.1371%2Fjournal.pbio.0020413&info=detail``

With the **event** parameter all raw data sent by the source are provided.
``/api/v3/articles?ids=10.1371%2Fjournal.pone.0036240,10.1371%2Fjournal.pbio.0020413&info=event``

With the **history** parameter all historical data are provided.
``/api/v3/articles?ids=10.1371%2Fjournal.pone.0036240,10.1371%2Fjournal.pbio.0020413&info=history``

### days=x or months=x
With either of these parameters, the metrics are provided for a timepoint a given number of days or months after publiation. The response format is the same as the default response.
``/api/v3/articles?ids=10.1371%2Fjournal.pone.0036240,10.1371%2Fjournal.pbio.0020413&days=30``

### year=x
The metrics are provided for a timepoint at the end of the given year. The response format is the same as the default response.
``/api/v3/articles?ids=10.1371%2Fjournal.pone.0036240,10.1371%2Fjournal.pbio.0020413&year=2011``

### source=x
Only provide metrics for a given source, or a list of sources. The response format is the same as the default response.
``/api/v3/articles?ids=10.1371%2Fjournal.pone.0036240,10.1371%2Fjournal.pbio.0020413&source=mendeley,crossref``

## Metrics
The metrics for every source are returned as total number, and separated in categories, e.g. ``html`` and ``pdf`` views for usage data, ``shares`` and ``groups`` for Mendeley, or ``shares``, ``likes`` and ``comments`` for Facebook. The same seven categories are always returned for every source to simplify parsing of API responses:

* **CiteULike**: shares

* **Mendeley**: shares, groups

* **Twitter**: comments

* **Facebook**: shares, likes, comments

* **CrossRef, PubMed, Nature Blogs, ResearchBlogging, ScienceSeeker**: citations

* **Wikipedia**: shares, citations

* **Counter, PubMed Central**: html, pdf

## Search
Search is not supported by the v3 API, users have to provide specific identifiers.

## Date and Time Format
All dates and times are in ISO 8601, e.g. ``2003-10-13T07:00:00Z``

## Null
The version 3 API returns ``null`` if no query was made, and ``0`` if the external API returns 0 events.

## Example Response
The example is in XML format, the JSON format looks accordingly.

    <?xml version="1.0" encoding="UTF-8"?>
    <articles>
      <article>
        <doi>10.1371/journal.pcbi.0010057</doi>
        <title>Ten Simple Rules for Getting Published</title>
        <url>http://www.ploscompbiol.org/article/info%3Adoi%2F10.1371%2Fjournal.pcbi.0010057</url>
        <mendeley>8ac72d10-6d04-11df-a2b2-0026b95e3eb7</mendeley>
        <pmid>16261197</pmid>
        <pmcid>1274296</pmcid>
        <publication_date>2005-10-28T07:00:00Z</publication_date>
        <update_date>2013-03-21T11:35:26Z</update_date>
        <sources>
          <source>
            <name>bloglines</name>
            <events_url nil="true"/>
            <metrics>
              <pdf nil="true"/>
              <html nil="true"/>
              <shares nil="true"/>
              <groups nil="true"/>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations>0</citations>
              <total>0</total>
            </metrics>
            <update_date>2009-04-06T20:13:09Z</update_date>
          </source>
          <source>
            <name>citeulike</name>
            <events_url nil="true"/>
            <metrics>
              <pdf nil="true"/>
              <html nil="true"/>
              <shares>122</shares>
              <groups nil="true"/>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations nil="true"/>
              <total>122</total>
            </metrics>
            <update_date>2013-03-05T06:53:10Z</update_date>
          </source>
          <source>
            <name>connotea</name>
            <events_url nil="true"/>
            <metrics>
              <pdf nil="true"/>
              <html nil="true"/>
              <shares nil="true"/>
              <groups nil="true"/>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations>14</citations>
              <total>14</total>
            </metrics>
            <update_date>2012-07-31T10:48:25Z</update_date>
          </source>
          <source>
            <name>crossref</name>
            <events_url nil="true"/>
            <metrics>
              <pdf nil="true"/>
              <html nil="true"/>
              <shares nil="true"/>
              <groups nil="true"/>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations>3</citations>
              <total>3</total>
            </metrics>
            <update_date>2013-03-06T23:34:56Z</update_date>
          </source>
          <source>
            <name>nature</name>
            <events_url nil="true"/>
            <metrics>
              <pdf nil="true"/>
              <html nil="true"/>
              <shares nil="true"/>
              <groups nil="true"/>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations>1</citations>
              <total>1</total>
            </metrics>
            <update_date>2013-01-07T01:37:49Z</update_date>
          </source>
          <source>
            <name>postgenomic</name>
            <events_url nil="true"/>
            <metrics>
              <pdf nil="true"/>
              <html nil="true"/>
              <shares nil="true"/>
              <groups nil="true"/>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations>7</citations>
              <total>7</total>
            </metrics>
            <update_date>2012-07-31T10:48:55Z</update_date>
          </source>
          <source>
            <name>pubmed</name>
            <events_url nil="true"/>
            <metrics>
              <pdf nil="true"/>
              <html nil="true"/>
              <shares nil="true"/>
              <groups nil="true"/>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations>4</citations>
              <total>4</total>
            </metrics>
            <update_date>2013-03-03T18:32:16Z</update_date>
          </source>
          <source>
            <name>scopus</name>
            <events_url nil="true"/>
            <metrics>
              <pdf nil="true"/>
              <html nil="true"/>
              <shares nil="true"/>
              <groups nil="true"/>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations>0</citations>
              <total>0</total>
            </metrics>
            <update_date>2013-02-01T04:05:17Z</update_date>
          </source>
          <source>
            <name>counter</name>
            <events_url>http://www.plosreports.org/services/rest?method=usage.stats&amp;doi=10.1371%2Fjournal.pcbi.0010057</events_url>
            <metrics>
              <pdf>0</pdf>
              <html>0</html>
              <shares nil="true"/>
              <groups nil="true"/>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations nil="true"/>
              <total>87160</total>
            </metrics>
            <update_date>2013-03-21T11:35:26Z</update_date>
          </source>
          <source>
            <name>researchblogging</name>
            <events_url nil="true"/>
            <metrics>
              <pdf nil="true"/>
              <html nil="true"/>
              <shares nil="true"/>
              <groups nil="true"/>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations>1</citations>
              <total>1</total>
            </metrics>
            <update_date>2013-03-13T08:20:07Z</update_date>
          </source>
          <source>
            <name>biod</name>
            <events_url nil="true"/>
            <metrics>
              <pdf nil="true"/>
              <html nil="true"/>
              <shares nil="true"/>
              <groups nil="true"/>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations nil="true"/>
              <total>0</total>
            </metrics>
            <update_date>2013-03-21T11:25:24Z</update_date>
          </source>
          <source>
            <name>wos</name>
            <events_url nil="true"/>
            <metrics>
              <pdf nil="true"/>
              <html nil="true"/>
              <shares nil="true"/>
              <groups nil="true"/>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations>13</citations>
              <total>13</total>
            </metrics>
            <update_date>2013-03-10T21:35:19Z</update_date>
          </source>
          <source>
            <name>pmc</name>
            <events_url nil="true"/>
            <metrics>
              <pdf>729</pdf>
              <html>3093</html>
              <shares nil="true"/>
              <groups nil="true"/>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations nil="true"/>
              <total>3822</total>
            </metrics>
            <update_date>2013-01-18T02:09:28Z</update_date>
          </source>
          <source>
            <name>facebook</name>
            <events_url nil="true"/>
            <metrics>
              <pdf nil="true"/>
              <html nil="true"/>
              <shares>39</shares>
              <groups nil="true"/>
              <comments>18</comments>
              <likes>38</likes>
              <citations nil="true"/>
              <total>95</total>
            </metrics>
            <update_date>2013-03-10T17:45:33Z</update_date>
          </source>
          <source>
            <name>mendeley</name>
            <events_url nil="true"/>
            <metrics>
              <pdf nil="true"/>
              <html nil="true"/>
              <shares>646</shares>
              <groups>11</groups>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations nil="true"/>
              <total>657</total>
            </metrics>
            <update_date>2013-03-01T02:57:35Z</update_date>
          </source>
          <source>
            <name>twitter</name>
            <events_url nil="true"/>
            <metrics>
              <pdf nil="true"/>
              <html nil="true"/>
              <shares nil="true"/>
              <groups nil="true"/>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations>19</citations>
              <total>19</total>
            </metrics>
            <update_date>2013-03-06T04:40:41Z</update_date>
          </source>
          <source>
            <name>wikipedia</name>
            <events_url nil="true"/>
            <metrics>
              <pdf nil="true"/>
              <html nil="true"/>
              <shares nil="true"/>
              <groups nil="true"/>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations>0</citations>
              <total>0</total>
            </metrics>
            <update_date>2013-03-13T14:16:05Z</update_date>
          </source>
          <source>
            <name>scienceseeker</name>
            <events_url nil="true"/>
            <metrics>
              <pdf nil="true"/>
              <html nil="true"/>
              <shares nil="true"/>
              <groups nil="true"/>
              <comments nil="true"/>
              <likes nil="true"/>
              <citations>0</citations>
              <total>0</total>
            </metrics>
            <update_date>2013-02-28T21:30:35Z</update_date>
          </source>
        </sources>
      </article>
    </articles>