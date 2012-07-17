RESTful API URLs generally correspond to HTML URLs; you can usually just add ".xml" or ".json" to the HTML (unsuffixed) URL and perform a GET request. Both XML and JSON formats are provided (CSV is also supported for the article index), though attribute arrangement might be different between formats (and might differ from the information included in the HTML presentation generated without the format suffix).

## Changes between ALM 1.0 and ALM 2.0

<table width="737" border="0" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td colspan="6" valign="top" width="737"><strong>Request parameters</strong><strong></strong></td>
</tr>
<tr>
<td colspan="2" valign="top" width="85"><strong> </strong></td>
<td colspan="2" valign="top" width="180"><strong>ALM 1.0</strong></td>
<td valign="top" width="76"><strong>ALM 2.0</strong></td>
<td valign="top" width="397"><strong>Comments</strong></td>
</tr>
<tr>
<td colspan="5" valign="top" width="340"><strong>General Options</strong><strong></strong></td>
<td valign="top" width="397"></td>
</tr>
<tr>
<td colspan="2" valign="top" width="85"></td>
<td valign="top" width="161">[json|xml|csv]</td>
<td colspan="2" valign="top" width="95">unchanged</td>
<td valign="top" width="397">Response format</td>
</tr>
<tr>
<td colspan="2" valign="top" width="85"></td>
<td valign="top" width="161">callback=x</td>
<td colspan="2" valign="top" width="95">unchanged</td>
<td valign="top" width="397">Will return JSONP</td>
</tr>
<tr>
<td colspan="2" valign="top" width="85"></td>
<td valign="top" width="161">api_key=API_KEY</td>
<td colspan="2" valign="top" width="95">unchanged</td>
<td valign="top" width="397">API key required for all requests</td>
</tr>
<tr>
<td colspan="5" valign="top" width="340"><strong>Information about a </strong><strong>collection of articles</strong></td>
<td valign="top" width="397"></td>
</tr>
<tr>
<td colspan="2" valign="top" width="85"><strong>Query</strong></td>
<td valign="top" width="161">/articles.[json|xml]?query=STRING&amp;api_key=API_KEY</td>
<td colspan="2" valign="top" width="95">unchanged</td>
<td valign="top" width="397">STRING is substring of DOI, useful to search for all articles in a particular journal. Example: "<strong>http://alm.plos.org/articles.json?query=journal.pmed
&amp;api_key=API_KEY"</strong></td>
</tr>
<tr>
<td colspan="2" valign="top" width="85"><strong>Options</strong></td>
<td valign="top" width="161">order=[doi|published_on]</td>
<td colspan="2" valign="top" width="95">unchanged</td>
<td valign="top" width="397">Order of results, options are <strong>order=doi</strong> (default) and <strong>order=published_on</strong></td>
</tr>
<tr>
<td colspan="2" valign="top" width="85"></td>
<td valign="top" width="161">cited=[0|1]</td>
<td colspan="2" valign="top" width="95">unchanged</td>
<td valign="top" width="397">Only include articles that have at least one citation (cited=1) or no citations (cited=0)</td>
</tr>
<tr>
<td colspan="5" valign="top" width="340"><strong>Information about a single article</strong></td>
<td valign="top" width="397"></td>
</tr>
<tr>
<td valign="top" width="76"><strong>Query</strong></td>
<td colspan="2" valign="top" width="170">/articles/DOI.[json|xml|csv]?api_key=API_KEY</td>
<td colspan="2" valign="top" width="95">unchanged</td>
<td valign="top" width="397">Example: "<strong>http://alm.plos.org/articles/10.1371/journal.pone.0006169.json?api_key=API_KEY"</strong></td>
</tr>
<tr>
<td valign="top" width="76"><strong>Options</strong></td>
<td colspan="2" valign="top" width="170">source=SOURCE</td>
<td colspan="2" valign="top" width="95">unchanged</td>
<td valign="top" width="397">Only return results for SOURCE. Ignored unless citations=1 and/or history=1</td>
</tr>
<tr>
<td valign="top" width="76"></td>
<td colspan="2" valign="top" width="170">citations=1</td>
<td colspan="2" valign="top" width="95">renamed</td>
<td valign="top" width="397">Renamed to events=1</td>
</tr>
<tr>
<td valign="top" width="76"></td>
<td colspan="2" valign="top" width="170">history=1</td>
<td colspan="2" valign="top" width="95">unchanged</td>
<td valign="top" width="397"></td>
</tr>
</tbody>
</table>
<table width="737" border="0" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td colspan="4" valign="top" width="737"><strong>Response attributes</strong></td>
</tr>
<tr>
<td valign="top" width="76"><strong> </strong></td>
<td valign="top" width="170"><strong>ALM 1.0</strong></td>
<td valign="top" width="95"><strong>ALM 2.0</strong></td>
<td valign="top" width="397"><strong>Comments</strong></td>
</tr>
<tr>
<td valign="top" width="76"></td>
<td valign="top" width="170">title</td>
<td valign="top" width="95">unchanged</td>
<td valign="top" width="397"></td>
</tr>
<tr>
<td valign="top" width="76"></td>
<td valign="top" width="170">doi</td>
<td valign="top" width="95">unchanged</td>
<td valign="top" width="397"></td>
</tr>
<tr>
<td valign="top" width="76"></td>
<td valign="top" width="170">pub_med</td>
<td valign="top" width="95">unchanged</td>
<td valign="top" width="397">PubMed ID (PMID)</td>
</tr>
<tr>
<td valign="top" width="76"></td>
<td valign="top" width="170">pub_med_central</td>
<td valign="top" width="95">unchanged</td>
<td valign="top" width="397">PubMed Central ID (PMCID)</td>
</tr>
<tr>
<td valign="top" width="76"></td>
<td valign="top" width="170">published</td>
<td valign="top" width="95">unchanged</td>
<td valign="top" width="397">Publication date in datetime format. Example:<strong> "2009-07-08T00:00:00-07:00"</strong></td>
</tr>
<tr>
<td valign="top" width="76"></td>
<td valign="top" width="170">updated_at</td>
<td valign="top" width="95">removed</td>
<td valign="top" width="397">In ALM 2.0 sources are updated in different intervals, use <strong>updated_at</strong> parameter of individual sources.</td>
</tr>
<tr>
<td valign="top" width="76"></td>
<td valign="top" width="170">citations_count</td>
<td valign="top" width="95">renamed and changed</td>
<td valign="top" width="397">Renamed to events_count. The number is the sum of the <strong>count</strong> attribute of all individual sources. The <strong>count</strong> attribute of individual sources is calculated differently in ALM 2.0 (see below).</td>
</tr>
<tr>
<td colspan="4" valign="top" width="737"><strong>Source attributes for requests about a single article (for events=1 and/or history=1)</strong></td>
</tr>
<tr>
<td valign="top" width="76"></td>
<td valign="top" width="170">source</td>
<td valign="top" width="95">unchanged</td>
<td valign="top" width="397">SOURCE name</td>
</tr>
<tr>
<td valign="top" width="76"></td>
<td valign="top" width="170">count</td>
<td valign="top" width="95">changed</td>
<td valign="top" width="397">In ALM 1.0 this is the number of citation elements, for sources that don't collect individual citations (see below) this number is therefore 1 or 2. In ALM 2.0 it is the total sum of all the values we get from the sources, and therefore very different from ALM 1.0 for sources that don't collect individual events (counter, biod, pmc, facebook, mendeley).</td>
</tr>
<tr>
<td valign="top" width="76"></td>
<td valign="top" width="170">public_url</td>
<td valign="top" width="95">unchanged</td>
<td valign="top" width="397"></td>
</tr>
<tr>
<td valign="top" width="76"></td>
<td valign="top" width="170">search_url</td>
<td valign="top" width="95">removed</td>
<td valign="top" width="397"></td>
</tr>
<tr>
<td valign="top" width="76"></td>
<td valign="top" width="170">updated_at</td>
<td valign="top" width="95">format changed</td>
<td valign="top" width="397">Changed from timestamp (e.g. <strong>1341158683</strong>) to datetime (e.g. "<strong>2012-07-02T20:28:35Z"</strong>) format</td>
</tr>
<tr>
<td valign="top" width="76"><strong>events=1</strong></td>
<td valign="top" width="170">citations</td>
<td valign="top" width="95">renamed</td>
<td valign="top" width="397">Renamed to events. A collection of citations/events.</td>
</tr>
<tr>
<td valign="top" width="76"></td>
<td valign="top" width="170">citation (for source counter, biod, pmc, facebook, or mendeley)</td>
<td valign="top" width="95">renamed and changed</td>
<td valign="top" width="397">In ALM 1.0 sources that don't collect individual citations have 1 or 2 citations. Each citation can contain <strong>views</strong> (counter, biod, pmc) or other attributes (Facebook, Mendeley). In ALM 2.0 sources that don't collect individual events have an event for every time information was collected (e.g. daily or weekly).</td>
</tr>
<tr>
<td valign="top" width="76"></td>
<td valign="top" width="170">citation (for source citeulike, crossref, scopus, or twitter)</td>
<td valign="top" width="95">renamed and changed</td>
<td valign="top" width="397">In ALM 1.0 sources that collect individual citations have citation attributes depending on the source, the data structure is changed. In ALM 2.0 sources that collect individual events have an <strong>event</strong> and<strong> event_url</strong>. The event attributes depend on the source, the data structure is unchanged.</td>
</tr>
<tr>
<td valign="top" width="76"><strong>history=1</strong></td>
<td valign="top" width="170">histories</td>
<td valign="top" width="95">changed</td>
<td valign="top" width="397">In ALM 1.0 counts are rolled up every month. In ALM 2.0 counts are reported for every data point (e.g. daily or weekly), and therefore are not directly comparable to ALM 1.0 historic data.</td>
</tr>
</tbody>
</table>

All ".json" requests can be made with JSONP support by including a querystring "callback" parameter; the result will be wrapped in a Javascript function call to that parameter's value, for ease of handling on the client side. For example:

`/articles/10.1371/bogus.json` would return something like this:

    {"article": {"doi": "10.1371/bogus", "pub_med": null, "pub_med_central": null, "updated_at": "2009-01-04T13:59:27-08:00", 
    "citations_count": 0}}

`/articles/10.1371/bogus.json?callback=x would return something like:`

    x({"article": {"doi": "10.1371/bogus", "pub_med": null, "pub_med_central": null, "updated_at": "2009-01-04T13:59:27-08:00", 
    "citations_count": 0}});

In XML requests, null values are returned as empty strings; in JSON requests, they're Javascript nulls.

Some requests aren't intended for high-volume use; they haven't been optimized and can currently take several seconds to execute.

In the examples, spaces have been removed for readability.

## Collections of articles
Retreive an array of all articles, each of which has the following attributes:

* `title`: title of the article
* `updated_at`: when the article was last updated from any source
* `pub_med`: the article's PubMed ID
* `pub_med_central`: the article's PubMedCentral ID
* `doi`: the article's DOI, without prefix
* `published`: when the article was published
* `citations_count`: the total number of citations from all sources for this article

Options:

* `cited=1` -- if 1, only include articles that have at least one citation; if 0, only include articles that have no citations.
* `query=journal.pbio` -- only include articles whose DOI includes the given substring; this turns into a "doi like '%journal.pbio%'" query.
* `order=doi` -- Sort the results; options include doi, published_on.
* Formats: .xml, .json, .csv

Examples:

[http://alm.plos.org/articles.xml](http://alm.plos.org/articles.xml)

    <articles type="array">
      <article title="Making the right connections: biological networks in the light of evolution"
        doi="10.1002/bies.200900043" 
        pub_med_central="2962804" 
        updated_at="2011-01-25 06:19:18 -0800"
        published="Wed Dec 31 00:00:00 -0800 1969"
        citations_count="7" 
        pub_med="19722181">
      </article>
      ...
    </articles>`

[http://alm.plos.org/articles.json](http://alm.plos.org/articles.json)

    [
      {
        "article" :
          {
            "title" : "Making the right connections: biological networks in the light of evolution",
            "updated_at" : "2011-01-25T06:19:18-08:00",
            "pub_med_central" : "2962804",
            "doi" : "10.1002/bies.200900043",
            "published" : "1969-12-31T00:00:00-08:00",
            "citations_count" : 7,
            "pub_med" : "19722181"
          }
      },
      ...
    ]

## Information about a single article
Shows information about one article, with options to include additional information:

* `title`: title of the article
* `updated_at`: when the article was last updated from any source
* `pub_med`: the article's PubMed ID
* `pub_med_central`: the article's PubMedCentral ID
* `doi`: the article's DOI, without prefix
* `published`: when the article was published
* `citations_count`: the total number of citations from all sources for this article

Options:

* citations=1 -- Also include the individual citing document URIs, grouped by source.
* history=1 -- Also include a historical record of citation counts per month (cumulative), grouped by source.

Examples:

[http://alm.plos.org/articles/info:doi%2F10.1371%2Fjournal.pcbi.0010052.xml?citations=1](http://alm.plos.org/articles/info:doi%2F10.1371%2Fjournal.pcbi.0010052.xml?citations=1)

    <article title="Bioinformatics Education?Perspectives and Challenges" doi="10.1371/journal.pcbi.0010052"
      pub_med="16322761" 
      pub_med_central="1289384" 
      updated_at="2009-01-04 14:05:58 -0800" 
      citations_count="3"
      published="Fri Nov 25 00:00:00 -0800 2005">
      <source source="CrossRef" count="1" updated_at="2009-01-04 14:05:54 -0800">
        <citations>
          <citation uri="http://dx.doi.org/10.1002/bmb.20217">
            <volume>36</volume>
            <doi>10.1002/bmb.20217</doi>
            <first_page>325</first_page>
            <journal_title>Biochemistry and Molecular Biology Education</journal_title>
            <year>2008</year>
            <contributors>Floriano WB</contributors>
            <uri>http://dx.doi.org/10.1002/bmb.20217</uri>
            <journal_abbreviation>Biochem. Mol. Biol. Educ.</journal_abbreviation>
            <article_title>A portable bioinformatics course for upper-division undergraduate curriculum in sciences
            </article_title>
            <issue>5</issue>
          </citation>
        </citations>
      </source>
      <source source="Connotea" public_url="http://www.connotea.org/uri/fd29070c7e006ca35afe2e22a5ad0e0a"
          updated_at="2009-03-20 02:02:01 -0700" search_url="http://www.connotea.org/" count="2">
        <citations>
          <citation uri="http://www.connotea.org/user/krmessner/uri/fd29070c7e006ca35afe2e22a5ad0e0a">
            <uri>http://www.connotea.org/user/krmessner/uri/fd29070c7e006ca35afe2e22a5ad0e0a</uri>
          </citation>
          <citation uri="http://www.connotea.org/user/morgan/uri/f3ffbd6a9f731d7bd7ed7eebc5e76f17">
            <uri>http://www.connotea.org/user/morgan/uri/f3ffbd6a9f731d7bd7ed7eebc5e76f17</uri>
          </citation>
        </citations>
      </source>
    </article>`

[http://alm.plos.org/articles/info:doi%2F10.1371%2Fjournal.pcbi.0010052.xml?citations=1&source=Connotea](http://alm.plos.org/articles/info:doi%2F10.1371%2Fjournal.pcbi.0010052.xml?citations=1&source=Connotea)

  	<article title="Bioinformatics Education?Perspectives and Challenges" 
      doi="10.1371/journal.pcbi.0010052"
      pub_med_central="1289384" 
      updated_at="2011-01-24 15:04:19 -0800" 
      published="Fri Nov 25 00:00:00 -0800 2005"
      citations_count="2" 
      pub_med="16322761">
  	  <source public_url="http://www.connotea.org/uri/fd29070c7e006ca35afe2e22a5ad0e0a"
  	    updated_at="2009-03-20 02:02:01 -0700" 
  	    search_url="http://www.connotea.org/" 
        count="2" 
  	    source="Connotea">
  	    <citations>
  	      <citation uri="http://www.connotea.org/user/krmessner/uri/fd29070c7e006ca35afe2e22a5ad0e0a">
  	        <uri>http://www.connotea.org/user/krmessner/uri/fd29070c7e006ca35afe2e22a5ad0e0a</uri>
  	      </citation>
  	      <citation uri="http://www.connotea.org/user/morgan/uri/f3ffbd6a9f731d7bd7ed7eebc5e76f17">
  	        <uri>http://www.connotea.org/user/morgan/uri/f3ffbd6a9f731d7bd7ed7eebc5e76f17</uri>
  	      </citation>
  	    </citations>
  	  </source>
    </article>