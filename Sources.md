The ALM application provides a number of public sources. Most sources require a user account with the service (see table below). The private ALM sources not made available here either use an internal application that is not available via public API (PLOS Usage Stats, PubMed Central Usage Stats, Twitter) or require a contract with the provider (Scopus, Web of Science). 

### Citations
* [CrossRef](https://github.com/articlemetrics/alm/wiki/crossref)
* [PubMed Central Citations](https://github.com/articlemetrics/alm/wiki/pubmed)
* [Wikipedia](https://github.com/articlemetrics/alm/wiki/wikipedia)

### Usage Stats
* [Copernicus](https://github.com/articlemetrics/alm/wiki/copernicus)

### Blog Coverage
* [Nature Blogs](https://github.com/articlemetrics/alm/wiki/nature)
* [Research Blogging](https://github.com/articlemetrics/alm/wiki/researchblogging)
* [ScienceSeeker](https://github.com/articlemetrics/alm/wiki/scienceseeker)

### Social Bookmarking
* [CiteULike](https://github.com/articlemetrics/alm/wiki/citeulike)
* [Mendeley](https://github.com/articlemetrics/alm/wiki/mendeley)

### Social Networks
* [Facebook](https://github.com/articlemetrics/alm/wiki/facebook)

### Private Sources
* PLOS Usage Stats
* PubMed Central Usage Stats
* Twitter
* Scopus
* Web of Science

### Planned Sources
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
<td valign="top" width=15%>2,000/hour</td>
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
<td valign="top" width=25%>ScienceSeeker</td>
<td valign="top" width=15%>no</td>
<td valign="top" width=15%>no</td>
<td valign="top" width=15%>XML</td>
<td valign="top" width=15%>REST</td>
<td valign="top" width=15%>unknown</td>
</tr>
<tr>
<td valign="top" width=25%>Wikipedia</td>
<td valign="top" width=15%>no</td>
<td valign="top" width=15%>no</td>
<td valign="top" width=15%>JSON</td>
<td valign="top" width=15%>REST</td>
<td valign="top" width=15%>unknown</td>
</tr>
</tbody>
</table>

## Event Information
Most sources return information about each individual event (citation, bookmark, etc.), and this information is summarized below. The exception are sources that don't return information about individual events because of privacy (all usage data, Facebook, Mendeley readers) or for licensing reasons (Scopus, Web of Science).

<table width=100% border="0" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td valign="top" width=25%><strong>Name</strong></td>
<td valign="top" width=15%><strong>ID</strong></td>
<td valign="top" width=15%><strong>URL</strong></td>
<td valign="top" width=15%><strong>Datetime</strong></td>
<td valign="top" width=15%><strong>Contributor</strong></td>
<td valign="top" width=15%><strong>Title</strong></td>
<td valign="top" width=15%><strong>Other</strong></td>
</tr>
<tr>
<td valign="top" width=25%>CiteULike</td>
<td valign="top" width=15%>&nbsp;</td>
<td valign="top" width=15%>url</td>
<td valign="top" width=15%>post_time</td>
<td valign="top" width=15%>username</td>
<td valign="top" width=15%>&nbsp;</td>
<td valign="top" width=15%>tag</td>
</tr>
<tr>
<td valign="top" width=25%>CrossRef</td>
<td valign="top" width=15%>doi</td>
<td valign="top" width=15%>doi</td>
<td valign="top" width=15%>&nbsp;</td>
<td valign="top" width=15%>contributor(s)</td>
<td valign="top" width=15%>title</td>
<td valign="top" width=15%>ISSN<br/>journal title<br/>journal abbreviation<br/>volume<br/>issue<br/>first page<br/>year<br/>publication type<br/>citation count</td>
</tr>
<tr>
<td valign="top" width=25%>Mendeley Groups</td>
<td valign="top" width=15%>&nbsp;</td>
<td valign="top" width=15%>&nbsp;</td>
<td valign="top" width=15%>date_added</td>
<td valign="top" width=15%>profile_id</td>
<td valign="top" width=15%>&nbsp;</td>
<td valign="top" width=15%>group_id</td>
</tr>
<tr>
<td valign="top" width=25%>Nature Blogs</td>
<td valign="top" width=15%>id</td>
<td valign="top" width=15%>url</td>
<td valign="top" width=15%>published_at</td>
<td valign="top" width=15%>&nbsp;</td>
<td valign="top" width=15%>title</td>
<td valign="top" width=15%>blog title<br/>blog url</td>
</tr>
<tr>
<td valign="top" width=25%>PubMed Central Citations</td>
<td valign="top" width=15%>pmcid</td>
<td valign="top" width=15%>pmcid</td>
<td valign="top" width=15%>&nbsp;</td>
<td valign="top" width=15%>&nbsp;</td>
<td valign="top" width=15%>&nbsp;</td>
<td valign="top" width=15%>&nbsp;</td>
</tr>
<tr>
<td valign="top" width=25%>Research Blogging</td>
<td valign="top" width=15%>&nbsp;</td>
<td valign="top" width=15%>post_URL</td>
<td valign="top" width=15%>published_date</td>
<td valign="top" width=15%>blogger_name</td>
<td valign="top" width=15%>post_title</td>
<td valign="top" width=15%>blog_name<br/>received_date</td>
</tr>
<tr>
<td valign="top" width=25%>ScienceSeeker</td>
<td valign="top" width=15%>id</td>
<td valign="top" width=15%>href</td>
<td valign="top" width=15%>updated</td>
<td valign="top" width=15%>author</td>
<td valign="top" width=15%>title</td>
<td valign="top" width=15%>summary<br/>category<br/>recommendations</td>
</tr>
<tr>
<td valign="top" width=25%>Twitter</td>
<td valign="top" width=15%>id</td>
<td valign="top" width=15%>url</td>
<td valign="top" width=15%>created_at</td>
<td valign="top" width=15%>username</td>
<td valign="top" width=15%>text</td>
<td valign="top" width=15%>user_profile_image</td>
</tr>
<tr>
<td valign="top" width=25%>Wikipedia</td>
<td valign="top" width=15%>&nbsp;</td>
<td valign="top" width=15%>url</td>
<td valign="top" width=15%>datetime</td>
<td valign="top" width=15%>&nbsp;</td>
<td valign="top" width=15%>title</td>
<td valign="top" width=15%>language<br/>namespace</td>
</tr>
</tbody>
</table>

## Creating a new source
Basically, each of the APIs that the ALM application is calling will be defined as a **source**. The ALM application provides a number of services to each source to help it get what it needs. Note the samples provided at [http://github.com/articlemetrics/alm/tree/master/app/models/sources](http://github.com/articlemetrics/alm/tree/master/app/models/sources).