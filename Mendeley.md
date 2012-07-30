Mendeley is a reference manager and social bookmarking tool.

<table width=100% border="0" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td valign="top" width=30%><strong>ALM Name</strong></td>
<td valign="top" width=70%>mendeley</td>
</tr>
<tr>
<td valign="top" width=20%><strong>ALM Configuration</strong></td>
<td valign="top" width=80%>staleness: 7.days<br/>batch_time_interval: 1.hour</td>
</tr>
<tr>
<td valign="top" width=20%><strong>ALM Core Attributes</strong></td>
<td valign="top" width=80%>date (as date_added)<br/>contributor (as profile_id)</td>
</tr>
<td valign="top" width=20%><strong>ALM Other Attributes</strong></td>
<td valign="top" width=80%>group_id</td>
</tr>
<tr>
<td valign="top" width=30%><strong>Protocol</strong></td>
<td valign="top" width=70%>REST</td>
</tr>
<tr>
<td valign="top" width=30%><strong>Format</strong></td>
<td valign="top" width=70%>JSON</td>
</tr>
<tr>
<td valign="top" width=20%><strong>Rate-limiting</strong></td>
<td valign="top" width=80%>150/hour</td>
</tr>
<tr>
<td valign="top" width=20%><strong>Authentication</strong></td>
<td valign="top" width=80%>OAuth 1.0</td>
</tr>
<tr>
<td valign="top" width=20%><strong>Restriction by IP Address</strong></td>
<td valign="top" width=80%>no</td>
</tr>
<tr>
<td valign="top" width=20%><strong>API URL</strong></td>
<td valign="top" width=80%>http://api.mendeley.com/oapi/documents/details/DOI/?type=doi&consumer_key=API_KEY</td>
</tr>
</tbody>
</table>

## Source Code
The source code is available [here](https://github.com/articlemetrics/alm/blob/master/app/models/sources/mendeley.rb). 

## Further Documentation
* [Mendeley API Documentation](http://apidocs.mendeley.com)
* [Mendeley Open API Developers Google Group](https://groups.google.com/forum/?fromgroups#!forum/mendeley-open-api-developers)