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

Queries for up to 100 articles at a time are supported.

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
    <article>
      <doi>10.1371/journal.pcbi.0010057</doi>
      <title>Ten Simple Rules for Getting Published</title>
      <url nil="true"/>
      <mendeley nil="true"/>
      <pmid>16261197</pmid>
      <pmcid>1274296</pmcid>
      <publication-date>2005-10-28T07:00:00Z</publication-date>
      <sources type="array">
        <source>
          <events-url nil="true"/>
          <name>bloglines</name>
          <metrics>
            <pdf nil="true"/>
            <html nil="true"/>
            <shares nil="true"/>
            <groups nil="true"/>
            <comments nil="true"/>
            <likes nil="true"/>
            <citations type="integer">0</citations>
            <total type="integer">0</total>
          </metrics>
          <update-date>2009-04-04T09:43:13Z</update-date>
        </source>
        <source>
          <events-url>http://www.citeulike.org/doi/10.1371/journal.pcbi.0010057</events-url>
          <name>citeulike</name>
          <metrics>
            <pdf nil="true"/>
            <html nil="true"/>
            <shares type="integer">119</shares>
            <groups nil="true"/>
            <comments nil="true"/>
            <likes nil="true"/>
            <citations nil="true"/>
            <total type="integer">119</total>
          </metrics>
          <update-date>2012-11-01T00:49:27Z</update-date>
        </source>
        <source>
          <events-url>http://www.connotea.org/uri/43c949a3a6624e8878b1f77c1ddd9ceb</events-url>
          <name>connotea</name>
          <metrics>
            <pdf nil="true"/>
            <html nil="true"/>
            <shares type="integer">14</shares>
            <groups nil="true"/>
            <comments nil="true"/>
            <likes nil="true"/>
            <citations nil="true"/>
            <total type="integer">14</total>
          </metrics>
          <update-date>2009-03-27T21:09:11Z</update-date>
        </source>
        <source>
          <events-url nil="true"/>
          <name>crossref</name>
          <metrics>
            <pdf nil="true"/>
            <html nil="true"/>
            <shares nil="true"/>
            <groups nil="true"/>
            <comments nil="true"/>
            <likes nil="true"/>
            <citations type="integer">3</citations>
            <total type="integer">3</total>
          </metrics>
          <update-date>2012-10-24T11:02:16Z</update-date>
        </source>
        <source>
          <events-url nil="true"/>
          <name>nature</name>
          <metrics>
            <pdf nil="true"/>
            <html nil="true"/>
            <shares nil="true"/>
            <groups nil="true"/>
            <comments nil="true"/>
            <likes nil="true"/>
            <citations type="integer">1</citations>
            <total type="integer">1</total>
          </metrics>
          <update-date>2012-09-12T01:24:19Z</update-date>
        </source>
        <source>
          <events-url>http://postgenomic.com/paper.php?doi=10.1371%2Fjournal.pcbi.0010057</events-url>
          <name>postgenomic</name>
          <metrics>
            <pdf nil="true"/>
            <html nil="true"/>
            <shares type="integer">7</shares>
            <groups nil="true"/>
            <comments nil="true"/>
            <likes nil="true"/>
            <citations nil="true"/>
            <total type="integer">7</total>
          </metrics>
          <update-date>2010-11-05T17:07:11Z</update-date>
        </source>
        <source>
          <events-url>http://www.ncbi.nlm.nih.gov/sites/entrez?db=pubmed&amp;cmd=link&amp;LinkName=pubmed_pmc_refs&amp;from_uid=16261197</events-url>
          <name>pubmed</name>
          <metrics>
            <pdf nil="true"/>
            <html nil="true"/>
            <shares nil="true"/>
            <groups nil="true"/>
            <comments nil="true"/>
            <likes nil="true"/>
            <citations type="integer">4</citations>
            <total type="integer">4</total>
          </metrics>
          <update-date>2012-11-01T00:16:22Z</update-date>
        </source>
        <source>
          <events-url nil="true"/>
          <name>scopus</name>
          <metrics>
            <pdf nil="true"/>
            <html nil="true"/>
            <shares nil="true"/>
            <groups nil="true"/>
            <comments nil="true"/>
            <likes nil="true"/>
            <citations type="integer">0</citations>
            <total type="integer">0</total>
          </metrics>
          <update-date>2012-11-01T00:09:41Z</update-date>
        </source>
        <source>
          <events-url>http://www.plosreports.org/services/rest?method=usage.stats&amp;doi=10.1371%2Fjournal.pcbi.0010057</events-url>
          <name>counter</name>
          <metrics>
            <pdf type="integer">15062</pdf>
            <html type="integer">68553</html>
            <shares nil="true"/>
            <groups nil="true"/>
            <comments nil="true"/>
            <likes nil="true"/>
            <citations nil="true"/>
            <total type="integer">83824</total>
          </metrics>
          <update-date>2012-10-30T17:00:48Z</update-date>
        </source>
        <source>
          <events-url>http://researchblogging.org/post-search/list?article=10.1371%2Fjournal.pcbi.0010057</events-url>
          <name>researchblogging</name>
          <metrics>
            <pdf nil="true"/>
            <html nil="true"/>
            <shares nil="true"/>
            <groups nil="true"/>
            <comments nil="true"/>
            <likes nil="true"/>
            <citations type="integer">1</citations>
            <total type="integer">1</total>
          </metrics>
          <update-date>2012-10-24T11:54:21Z</update-date>
        </source>
        <source>
          <events-url nil="true"/>
          <name>biod</name>
          <metrics>
            <pdf type="integer">0</pdf>
            <html type="integer">0</html>
            <shares nil="true"/>
            <groups nil="true"/>
            <comments nil="true"/>
            <likes nil="true"/>
            <citations nil="true"/>
            <total type="integer">0</total>
          </metrics>
          <update-date>2012-10-30T16:44:54Z</update-date>
        </source>
        <source>
          <events-url>http://gateway.webofknowledge.com/gateway/Gateway.cgi?GWVersion=2&amp;SrcApp=PARTNER_APP&amp;SrcAuth=PLoSCEL&amp;KeyUT=000234713100001&amp;DestLinkType=CitingArticles&amp;DestApp=WOS_CPL&amp;UsrCustomerID=c642dd6a62e245b029e19b27ca7f6b1c</events-url>
          <name>wos</name>
          <metrics>
            <pdf nil="true"/>
            <html nil="true"/>
            <shares nil="true"/>
            <groups nil="true"/>
            <comments nil="true"/>
            <likes nil="true"/>
            <citations type="integer">13</citations>
            <total type="integer">13</total>
          </metrics>
          <update-date>2012-10-27T07:03:41Z</update-date>
        </source>
        <source>
          <events-url nil="true"/>
          <name>pmc</name>
          <metrics>
            <pdf type="integer">687</pdf>
            <html type="integer">2586</html>
            <shares nil="true"/>
            <groups nil="true"/>
            <comments nil="true"/>
            <likes nil="true"/>
            <citations nil="true"/>
            <total type="integer">3273</total>
          </metrics>
          <update-date>2012-10-03T05:11:37Z</update-date>
        </source>
        <source>
          <events-url nil="true"/>
          <name>facebook</name>
          <metrics>
            <pdf nil="true"/>
            <html nil="true"/>
            <shares type="integer">48</shares>
            <groups nil="true"/>
            <comments type="integer">19</comments>
            <likes type="integer">42</likes>
            <citations nil="true"/>
            <total type="integer">109</total>
          </metrics>
          <update-date>2012-10-24T03:51:17Z</update-date>
        </source>
        <source>
          <events-url>http://api.mendeley.com/research/ten-simple-rules-getting-published-7/</events-url>
          <name>mendeley</name>
          <metrics>
            <pdf nil="true"/>
            <html nil="true"/>
            <shares type="integer">548</shares>
            <groups type="integer">11</groups>
            <comments nil="true"/>
            <likes nil="true"/>
            <citations nil="true"/>
            <total type="integer">559</total>
          </metrics>
          <update-date>2012-10-26T01:50:40Z</update-date>
        </source>
        <source>
          <events-url nil="true"/>
          <name>twitter</name>
          <metrics>
            <pdf nil="true"/>
            <html nil="true"/>
            <shares nil="true"/>
            <groups nil="true"/>
            <comments type="integer">16</comments>
            <likes nil="true"/>
            <citations nil="true"/>
            <total type="integer">16</total>
          </metrics>
          <update-date>2012-10-27T21:39:13Z</update-date>
        </source>
        <source>
          <events-url nil="true"/>
          <name>wikipedia</name>
          <metrics>
            <pdf nil="true"/>
            <html nil="true"/>
            <shares type="integer">0</shares>
            <groups nil="true"/>
            <comments nil="true"/>
            <likes nil="true"/>
            <citations type="integer">0</citations>
            <total type="integer">0</total>
          </metrics>
          <update-date>2012-10-15T04:03:04Z</update-date>
        </source>
      </sources>
    </article>