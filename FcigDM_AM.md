# Australian Museum: primary collection management system darwincore export #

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
<td><a href='http://goo.gl/w1Z9m'>http://goo.gl/w1Z9m</a></td>
<td><a href='FcigDM_AM'>FcigDM_AM</a></td>
</tr>

<tr>
<td valign='top'><b>Source data system</b></td>
<td cellpadding='0'>

<table><thead><th> Collection management software </th><th> <a href='http://www.kesoftware.com/emu'>KE EMu on Linux</a> </th></thead><tbody>
<tr><td> Database backend </td><td> texpress </td></tr>
<tr><td> Exporter's execution environment </td><td> bash (linux command shell) </td></tr>
<tr><td> Adhoc query </td><td> texql </td></tr>
<tr><td> Bulk export method </td><td> texkfdump, texexport </td></tr>
<tr><td> Schema reporting </td><td> texdescribe </td></tr>
<tr><td> <a href='DataStandardsDwC'>DwC</a> mapping </td><td> awk script </td></tr>
<tr><td> Compression, transmission </td><td> gzip, sftp to upload.ala.org.au </td></tr></tbody></table>

</td>
</tr>


<tr>
<td valign='top'><b>Output data</b></td>
<td><a href='DataStandardsDwC'>Darwincore csv (simple-dwc) format</a> with non-standard FCIG extensions<br>
<br>
<table><thead><th> institutionCode </th><th> "AM" </th></thead><tbody>
<tr><td> dcterms:type </td><td> "PhysicalObject" </td></tr>
<tr><td> basisOfRecord </td><td> "PreservedSpecimen" </td></tr></tbody></table>

Data availability:<br>
<table><thead><th> AM data before export </th><th> <a href='http://australianmuseum.net.au/Australian-Museum-Collection-Search'>http://australianmuseum.net.au/Australian-Museum-Collection-Search</a> </th></thead><tbody>
<tr><td> AM data at export </td><td> not generally available - contact data manager </td></tr>
<tr><td> AM data after atlas (biocache) ingest </td><td> <a href='http://biocache.ala.org.au/occurrences/search?fq=data_resource_uid:dr340#'>http://goo.gl/Gkiba</a> </td></tr></tbody></table>

</td>
</tr>


<tr>
<td valign='top'><b><a href='https://github.com/AtlasOfLivingAustralia/ala-dataquality/wiki/CompletenessModel'>Completeness model</a></b></td>
<td><a href='http://goo.gl/dB4W6'>http://goo.gl/dB4W6</a></td>
<td><a href='https://docs.google.com/folder/d/0ByNWJFdh4pHZZTExOTU5ZTMtNjE4Yy00ODk0LWIxNzktOGRhZTczZDgxMmUz/edit'>Google docs -&gt; Data management -&gt; CompletenessDwC -&gt; am-emu.dwccm.26</a></td>
</tr>

<tr>
<td valign='top'><b>Source code</b></td>
<td><a href='http://goo.gl/kI0d8'>http://goo.gl/kI0d8</a></td>
<td><a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am</a></td>
</tr>

<tr>
<td valign='top'><b>Usage doco</b></td>
<td><a href='http://goo.gl/Aw6Zy'>http://goo.gl/Aw6Zy</a></td>
<td><a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/am%20cms%20doco.20130103.pdf'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/am%20cms%20doco.20130103.pdf</a></td>
</tr>

<tr>
<td valign='top'><b>Final status report</b></td>
<td><a href='http://goo.gl/8E2b0'>http://goo.gl/8E2b0</a></td>
<td><a href='http://goo.gl/x9Yo1'>Google docs ➢ Communications ➢ Data management ➢ Mobilisation reports</a> ➢ finalreport.am.odt</td>
</tr>
<tr>
<td><a href='http://goo.gl/tEioQ'>http://goo.gl/tEioQ</a></td>
<td>finalreport.am.pdf (under the same directory)</td>
</tr>

</table>


## Behavioural diagrams ##

_From usage documentation https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/am%20cms%20doco.20130103.pdf..._

There are five parts to the exporter:
  * the main script ([dwcdm2.sh](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/dwcdm2.sh)),
  * the disciplines-list (disciplines-list),
  * the sub-script ([dwcdm2dsx.sh](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/dwcdm2dsx.sh)),
  * the data mapping scripts ([ozdc\_full.awk](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/ozdc_full.awk), [ozdc\_id.awk](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/ozdc_id.awk)), and
  * the update script (amupdate.sh).

### dwcdm2.sh ###
The first export component is a bash shell script, /amexport/dwcdm2.sh, which is the entry point for running an
export – this script prepares the export directory, reads in disciplines-list and calls the sub-script dwcdm2dsx.sh
for each non-comment line (no leading #), bundles the export on completion and sends to specified servers using
sftp.

The second export component is the text file, /amexport/disciplines-list, which controls the behaviour of the main
script dwdm2.sh. Disciplines matching the SecDepartment field should be entered here, one per line. Comment
lines (beginning with #) and blank lines are ignored. Comment out disciplines to do a partial export. If you delete or
rename this file, dwcdm2.sh will rebuild it from the database.
Note: this is a costly operation (roughly 2 hours) and no subsequent exports will occur, to allow for any unwanted
disciplines to be excluded by deletion or comment.

[![](http://ala-datamob.googlecode.com/svn/wiki/FcigDM/am-dwcdm2.sh.png)](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/dwcdm2.sh)<br>
<i>Activity diagram for <a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/dwcdm2.sh'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/dwcdm2.sh</a></i>

<h3>dwcdm2dsx.sh</h3>
The third export component is a bash shell script, /amexport/dwcdm2dsx.sh, which is called by dwcdm2.sh for<br>
each line in the disciplines-list, and handles exporting the full list of current id's, as well as the partial or full export<br>
depending. Scripts ozdc_full.awk and ozdc_id.awk are called by dwcdm2dsx.sh, and handle mapping between<br>
an emu export and a darwincore csv. The output file DISCIPLINE-dwcid.csv is converted by ozdc_id.awk while<br>
DISCIPLINE-dwcdata.csv is converted by ozdc_full.awk.<br>
<br>
<a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/dwcdm2dsx.sh'><img src='http://ala-datamob.googlecode.com/svn/wiki/FcigDM/am-dwcdm2dsx.sh.png' /></a><br>
<i>Activity diagram for <a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/dwcdm2dsx.sh'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/dwcdm2dsx.sh</a></i>

<h3>ozdc_full.awk, ozdc_id.awk</h3>
The fourth export component are the awk scripts, /amexport/ozdc_full.awk and /amexport/ozdc_id.awk. These<br>
scripts handle the mapping between an emu export and a darwincore csv – they are called on by dwcdm2dsx.sh<br>
to convert data inline before output csv files are written by dwcdm2.sh.<br>
<br>
<a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/ozdc_full.awk'><img src='http://ala-datamob.googlecode.com/svn/wiki/FcigDM/am-ozdwc.awk.png' /></a><br>
<i>Activity diagram for <a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/ozdc_full.awk'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/ozdc_full.awk</a> and <a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/ozdc_id.awk'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/am/ozdc_id.awk</a></i>
