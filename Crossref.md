CrossRef is a non-profit organization that enables cross-publisher citation linking of the scholarly literature via Digital Object Identifiers (DOIs). CrossRef member organizations can use the **Cited-by** Linking service that provides basic information about the scholarly literature citing a particular DOI. All others can use the CrossRef OpenURL service which provides citation counts, but no information about the citing literature. OpenURL support is not yet implemented in the ALM application.

<table width=100% border="0" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td valign="top" width=30%><strong>Protocol</strong></td>
<td valign="top" width=70%>REST</td>
</tr>
<tr>
<td valign="top" width=30%><strong>Format</strong></td>
<td valign="top" width=70%>XML</td>
</tr>
<tr>
<td valign="top" width=20%><strong>Rate-limiting</strong></td>
<td valign="top" width=80%>unknown</td>
</tr>
<tr>
<td valign="top" width=20%><strong>Authentication</strong></td>
<td valign="top" width=80%>username and password</td>
</tr>
<tr>
<td valign="top" width=20%><strong>API Registration URL</strong></td>
<td valign="top" width=80%>http://www.crossref.org/requestaccount/</td>
</tr>
<tr>
<td valign="top" width=20%><strong>Restriction by IP Address</strong></td>
<td valign="top" width=80%>no</td>
</tr>
<tr>
<td valign="top" width=20%><strong>API URL</strong></td>
<td valign="top" width=80%>http://doi.crossref.org/servlet/getForwardLinks?usr=USERNAME&pwd=PASSWORD&doi=DOI</td>
</tr>
<tr>
<td valign="top" width=20%><strong>ALM Configuration</strong></td>
<td valign="top" width=80%>staleness: 7.days<br/>batch_time_interval: 1.hour</td>
</tr>
</tbody>
</table>

## Example Response

## Source Code
The source code is available [here](https://github.com/articlemetrics/alm/blob/master/app/models/sources/cross_ref.rb) 

## Further Documentation
* [CrossRef Cited-by Linking](http://www.crossref.org/citedby.html)
* [Using the OpenURL Query Interface](http://help.crossref.org/#using_the_open_url_resolver)