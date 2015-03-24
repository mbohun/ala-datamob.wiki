# Australian National Wildlife Collection: primary collection management system darwincore export #

## Introduction ##
This is an implementation of a darwincore export, for one of the [FCIG-OZCAM participants](FcigDM).

## Artefacts and synopsis ##

<table cellpadding='4' cellspacing='0' border='1' width='90%'>

<tr>
<td><b>Item</b></td>
<td><b>Short URL</b></td>
<td><b>Details (or long URL)</b></td>
</tr>

<tr>
<td><b>This wiki page</b></td>
<td><a href='http://goo.gl/kbSG4'>http://goo.gl/kbSG4</a></td>
<td><a href='FcigDM_ANWC'>FcigDM_ANWC</a></td>
</tr>

<tr>
<td valign='top'><b>Source data system</b></td>
<td cellpadding='0'>

<table><thead><th> Collection management software </th><th> bespoke SQL Server data store with MS-Access user interface </th></thead><tbody>
<tr><td> Exporter's execution environment </td><td> windows command line and sql-server powershell </td></tr>
<tr><td> Adhoc query </td><td> t-sql </td></tr>
<tr><td> Bulk export method </td><td> <i>powershell's</i> 'Export-CSV' instruction </td></tr>
<tr><td> Schema reporting </td><td> <i>SQL Server Management Studio's</i> 'Database tasks>Generate scripts' function </td></tr>
<tr><td> <a href='DataStandardsDwC'>DwC</a> mapping </td><td> t-sql query </td></tr>
<tr><td> Compression, transmission </td><td> <a href='http://www.7-zip.org/'>7zip</a>, <i><a href='http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html'>Putty's</a></i> psftp to upload.ala.org.au </td></tr></tbody></table>

</td>
</tr>


<tr>
<td valign='top'><b>Output data</b></td>
<td><a href='DataStandardsDwC'>Darwincore csv (simple-dwc) format</a> with non-standard FCIG extensions<br>
<br>
<table><thead><th> institutionCode </th><th> "ANWC" </th></thead><tbody>
<tr><td> dcterms:type </td><td> "PhysicalObject" </td></tr>
<tr><td> basisOfRecord </td><td> "PreservedSpecimen" </td></tr></tbody></table>

Data availability:<br>
<table><thead><th> ANWC data before export </th><th>  </th></thead><tbody>
<tr><td> ANWC data at export </td><td>  </td></tr>
<tr><td> ANWC data after atlas (biocache) ingest </td><td> <a href='http://biocache.ala.org.au/occurrences/search?q=*:*&fq=data_resource_uid:dr341'>http://goo.gl/bDRLn</a> </td></tr></tbody></table>

</td>
</tr>


<tr>
<td valign='top'><b><a href='https://github.com/AtlasOfLivingAustralia/ala-dataquality/wiki/CompletenessModel'>Completeness model</a></b></td>
<td><a href='http://goo.gl/kIhG0'>http://goo.gl/kIhG0</a></td>
<td><a href='https://docs.google.com/folder/d/0ByNWJFdh4pHZZTExOTU5ZTMtNjE4Yy00ODk0LWIxNzktOGRhZTczZDgxMmUz/edit'>Google docs -&gt; Data management -&gt; CompletenessDwC -&gt; anwc.dwccm.26</a></td>
</tr>

<tr>
<td valign='top'><b>Source code</b></td>
<td><a href='http://goo.gl/00wSg'>http://goo.gl/00wSg</a></td>
<td><a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anwc'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anwc</a></td>
</tr>

<tr>
<td valign='top'><b>Usage doco</b></td>
<td><a href='http://goo.gl/jXIYd'>http://goo.gl/jXIYd</a></td>
<td><a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anwc/anwc%20cms%20doco.20130103.pdf'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anwc/anwc%20cms%20doco.20130103.pdf</a></td>
</tr>

<tr>
<td valign='top'><b>Final status report</b></td>
<td><a href='http://goo.gl/kA6Dm'>http://goo.gl/kA6Dm</a></td>
<td><a href='http://goo.gl/x9Yo1'>Google docs ➢ Communications ➢ Data management ➢ Mobilisation reports</a> ➢ finalreport.anwc.odt</td>
</tr>
<tr>
<td><a href='http://goo.gl/iT25T'>http://goo.gl/iT25T</a></td>
<td>finalreport.anwc.pdf (under the same directory)</td>
</tr>

</table>


## Behavioural diagrams ##

_From usage documentation https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anwc/anwc%20cms%20doco.20130103.pdf..._

There are two parts to the exporter:
  * the batch file ([anwc\_dwc.bat](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anwc/anwc_dwc.bat)),
  * the sql query ([anwc\_dwc.sql](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anwc/anwc_dwc.sql))

### anwc\_dwc.bat ###
The first export component is a bash shell script, anwc\_dwc.bat, which is the entry point for running an export. This batch script encourages powershell.exe to connect to the sqlserver database and obtain the result of the query (see anwc\_dwc.sql) into darwincore-csv format; it then compresses the data using 7zip.exe and uploads the file to the upload.ala.org.au sftp server using psftp.exe.

[![](http://ala-datamob.googlecode.com/svn/wiki/FcigDM/anwc-anwc_dwc.bat.png)](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anwc/anwc_dwc.bat)<br>
<i>Activity diagram for <a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anwc/anwc_dwc.bat'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anwc/anwc_dwc.bat</a></i>

<h3>anwc_dwc.sql</h3>
The second export component is the sqlsvr query, anwc_dwc.sql, which is called by the batch file and powershell.exe. This must reside in the same directory as the batch file. It will extract data, joining source tables and introducing constants where necessary. Output is to anwc-dwcdata.csv in the same directory as the batch file.<br>
<br>
<a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anwc/anwc_dwc.sql'><img src='http://ala-datamob.googlecode.com/svn/wiki/FcigDM/anwc-anwc_dwc.sql.png' /></a><br>
<a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anwc/anwc_dwc.sql'><img src='http://ala-datamob.googlecode.com/svn/wiki/FcigDM/anwc-anwc_dwc.sql-ddconv.png' /></a><br>
<i>Activity diagrams for <a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anwc/anwc_dwc.sql'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anwc/anwc_dwc.sql</a></i>
