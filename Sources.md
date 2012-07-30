The ALM application provides a number of public sources. Most sources require a user account with the service (see table below). The private ALM sources either use an internal application that is not available via public API (PLOS Usage Stats, PubMed Central Usage Stats, Twitter) or require a contract with the provider (Web of Science). 

### Citations
* [CrossRef](https://github.com/articlemetrics/alm/wiki/crossref)
* [PubMed Central Citations](https://github.com/articlemetrics/alm/wiki/pubmed)
* [Scopus](https://github.com/articlemetrics/alm/wiki/scopus)

### Blog Coverage
* [Nature Blogs](https://github.com/articlemetrics/alm/wiki/nature)
* [Research Blogging](https://github.com/articlemetrics/alm/wiki/researchblogging)

### Social Bookmarking
* [CiteULike](https://github.com/articlemetrics/alm/wiki/citeulike)
* [Mendeley](https://github.com/articlemetrics/alm/wiki/mendeley)

### Social Networks
* [Facebook](https://github.com/articlemetrics/alm/wiki/facebook)

### Private Sources
* PLOS Usage Stats
* PubMed Central Usage Stats
* Twitter
* Web of Science

### Planned Sources
* Wikipedia
* Microsoft Academic Search
* Google+
* CiteXplore

Please use the [Issue Tracker](https://github.com/articlemetrics/alm/issues) for questions or feedback regarding sources.

<table width=100% border="0" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td valign="top" width=25%><strong>Name</strong></td>
<td valign="top" width=15%><strong>Authentication</strong></td>
<td valign="top" width=15%><strong>IP Restriction</strong></td>
<td valign="top" width=15%><strong>Format</strong></td>
<td valign="top" width=15%><strong>Protocol</strong></td>
<td valign="top" width=15%><strong>Rate-limiting</strong></td>
</tr>
<tr>
<td valign="top" width=25%>CiteULike</td>
<td valign="top" width=15%>no</td>
<td valign="top" width=15%>no</td>
<td valign="top" width=15%>XML</td>
<td valign="top" width=15%>REST</td>
<td valign="top" width=15%>unknown</td>
</tr>
<tr>
<td valign="top" width=25%>CrossRef</td>
<td valign="top" width=15%>username<br/>password</td>
<td valign="top" width=15%>no</td>
<td valign="top" width=15%>XML</td>
<td valign="top" width=15%>REST</td>
<td valign="top" width=15%>unknown</td>
</tr>
<tr>
<td valign="top" width=25%>Facebook</td>
<td valign="top" width=15%>OAuth 2.0</td>
<td valign="top" width=15%>no</td>
<td valign="top" width=15%>JSON</td>
<td valign="top" width=15%>REST</td>
<td valign="top" width=15%>varies</td>
</tr>
<tr>
<td valign="top" width=25%>Mendeley</td>
<td valign="top" width=15%>OAuth 1.0</td>
<td valign="top" width=15%>no</td>
<td valign="top" width=15%>JSON</td>
<td valign="top" width=15%>REST</td>
<td valign="top" width=15%>150/hour</td>
</tr>
<tr>
<td valign="top" width=25%>Nature Blogs</td>
<td valign="top" width=15%>API key</td>
<td valign="top" width=15%>no</td>
<td valign="top" width=15%>JSON</td>
<td valign="top" width=15%>REST</td>
<td valign="top" width=15%>2/sec<br/>5,000/day</td>
</tr>
<tr>
<td valign="top" width=25%>PubMed Central Citations</td>
<td valign="top" width=15%>no</td>
<td valign="top" width=15%>no</td>
<td valign="top" width=15%>XML</td>
<td valign="top" width=15%>REST</td>
<td valign="top" width=15%>unknown</td>
</tr>
<tr>
<td valign="top" width=25%>Research Blogging</td>
<td valign="top" width=15%>username<br/>password</td>
<td valign="top" width=15%>no</td>
<td valign="top" width=15%>XML</td>
<td valign="top" width=15%>REST</td>
<td valign="top" width=15%>unknown</td>
</tr>
<tr>
<td valign="top" width=25%>Scopus</td>
<td valign="top" width=15%>username<br/>password</td>
<td valign="top" width=15%>yes</td>
<td valign="top" width=15%>XML</td>
<td valign="top" width=15%>SOAP</td>
<td valign="top" width=15%>unknown</td>
</tr>
</tbody>
</table>

Most sources return information about each individual event (citation, bookmark, etc.), and this information is summarized below. The exception are sources that don't return information about individual events for privacy reasons (all usage data, Facebook, Mendeley readers) or because of licensing reasons (Scopus, Web of Science).

<table width=100% border="0" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td valign="top" width=20%><strong>Name</strong></td>
<td valign="top" width=10%><strong>Authentication</strong></td>
<td valign="top" width=10%><strong>Format</strong></td>
<td valign="top" width=10%><strong>ID</strong></td>
<td valign="top" width=10%><strong>URL</strong></td>
<td valign="top" width=10%><strong>Date</strong></td>
<td valign="top" width=10%><strong>Contributor</strong></td>
<td valign="top" width=10%><strong>Text</strong></td>
<td valign="top" width=10%><strong>Other Attributes</strong></td>
</tr>
<tr>
<td valign="top" width=20%>CiteULike</td>
<td valign="top" width=10%>No</td>
<td valign="top" width=10%>XML</td>
<td valign="top" width=10%>&nbsp;</td>
<td valign="top" width=10%>URL</td>
<td valign="top" width=10%>Post_time</td>
<td valign="top" width=10%>Username</td>
<td valign="top" width=10%>&nbsp;</td>
<td valign="top" width=10%>Tag</td>
</tr>
<tr>
<td valign="top" width=20%>CrossRef</td>
<td valign="top" width=10%>Username<br/>Password</td>
<td valign="top" width=10%>XML</td>
<td valign="top" width=10%>DOI</td>
<td valign="top" width=10%>DOI</td>
<td valign="top" width=10%>&nbsp;</td>
<td valign="top" width=10%>Contributor(s)</td>
<td valign="top" width=10%>&nbsp;</td>
<td valign="top" width=10%>&nbsp;</td>
</tr>
<tr>
<td valign="top" width=20%>PubMed Central</td>
<td valign="top" width=10%>No</td>
<td valign="top" width=10%>XML</td>
<td valign="top" width=10%>PMCID</td>
<td valign="top" width=10%>PMCID</td>
<td valign="top" width=10%>&nbsp;</td>
<td valign="top" width=10%>&nbsp;</td>
<td valign="top" width=10%>&nbsp;</td>
<td valign="top" width=10%>&nbsp;</td>
</tr>
<tr>
<td valign="top" width=20%>Research Blogging</td>
<td valign="top" width=10%>Username<br/>Password</td>
<td valign="top" width=10%>XML</td>
<td valign="top" width=10%>&nbsp;</td>
<td valign="top" width=10%>post_URL</td>
<td valign="top" width=10%>published_date</td>
<td valign="top" width=10%>blogger_name</td>
<td valign="top" width=10%>&nbsp;</td>
<td valign="top" width=10%>post_title<br/>blog_name<br/>received_date</td>
</tr>
</tbody>
</table>

## Creating a new source
Basically, each of the APIs that the ALM application is calling will be defined as a "source". The source stores the data it collects into MySQL with YAML. The ALM application provides a number of services to each source to help it get what it needs. Note the samples provided at [http://github.com/articlemetrics/alm/tree/master/app/models/sources](http://github.com/articlemetrics/alm/tree/master/app/models/sources)

Once a source is defined and the file passed into the sources folder. Visit the ALM application and you'll be able to configure it for use.