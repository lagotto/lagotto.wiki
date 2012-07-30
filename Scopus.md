Scopus is an abstract and citation database of the research literature and quality web sources run by Elsevier. Support for the REST version of the Scopus API is planned.

<table width=100% border="0" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td valign="top" width=30%><strong>ALM Name</strong></td>
<td valign="top" width=70%>scopus</td>
</tr>
<tr>
<td valign="top" width=20%><strong>ALM Configuration</strong></td>
<td valign="top" width=80%>staleness: 7.days<br/>batch_time_interval: 1.hour</td>
</tr>
<tr>
<td valign="top" width=20%><strong>ALM Core Attributes</strong></td>
<td valign="top" width=80%>&nbsp;</td>
</tr>
<td valign="top" width=20%><strong>ALM Other Attributes</strong></td>
<td valign="top" width=80%>&nbsp;</td>
</tr>
<tr>
<td valign="top" width=30%><strong>Protocol</strong></td>
<td valign="top" width=70%>SOAP</td>
</tr>
<tr>
<td valign="top" width=30%><strong>Format</strong></td>
<td valign="top" width=70%>XML</td>
</tr>
<tr>
<td valign="top" width=20%><strong>Rate-limiting</strong></td>
<td valign="top" width=80%>yes</td>
</tr>
<tr>
<td valign="top" width=20%><strong>Authentication</strong></td>
<td valign="top" width=80%>username<br/>password</td>
</tr>
<tr>
<td valign="top" width=20%><strong>Restriction by IP Address</strong></td>
<td valign="top" width=80%>yes</td>
</tr>
<tr>
<td valign="top" width=20%><strong>API URL</strong></td>
<td valign="top" width=80%>&nbsp;</td>
</tr>
</tbody>
</table>

## Source Code
The source code is available [here](https://github.com/articlemetrics/alm/blob/master/app/models/sources/scopus.rb) and [here](https://github.com/articlemetrics/alm/blob/master/app/models/sources/). 

## Further Documentation
* [Scopus API](http://www.scopus.com/scsearchapi/)
* Need to [request a Consumer ID](http://searchapidocs.scopus.com/scapi_faq_vers_1.htm) and sign SCOPUS agreements
* Need to request API docs from Scopus.
* Get Cited By Request is wrapped in a SOAP Body element. It contains request information to be included in your Get Cited By Count.
* URL to SCOPUS requires either authenticated IP or MD5 parameter