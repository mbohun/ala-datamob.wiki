# South Australian Museum Australia: primary collection management system darwincore export #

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
<td><a href='http://goo.gl/paUZ9'>http://goo.gl/paUZ9</a></td>
<td><a href='FcigDM_SAM'>FcigDM_SAM</a></td>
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
<table><thead><th> institutionCode </th><th> "SAMA" </th></thead><tbody>
<tr><td> dcterms:type </td><td> "PhysicalObject" </td></tr>
<tr><td> basisOfRecord </td><td> "PreservedSpecimen" </td></tr></tbody></table>

Data availability:<br>
<table><thead><th> SAM data before export </th><th> some metadata at <a href='http://www.samuseum.sa.gov.au/science'>http://www.samuseum.sa.gov.au/science</a>, but most complete record via biocache </th></thead><tbody>
<tr><td> SAM data at export </td><td> not generally available - contact data manager </td></tr>
<tr><td> SAM data after atlas (biocache) ingest </td><td> <a href='http://biocache.ala.org.au/occurrences/search?fq=data_resource_uid:dr346'>http://goo.gl/7tVs6</a> </td></tr></tbody></table>

</td>
</tr>


<tr>
<td valign='top'><b><a href='https://github.com/AtlasOfLivingAustralia/ala-dataquality/wiki/CompletenessModel'>Completeness model</a></b></td>
<td><a href='http://goo.gl/Qm8lT'>http://goo.gl/Qm8lT</a></td>
<td><a href='https://docs.google.com/folder/d/0ByNWJFdh4pHZZTExOTU5ZTMtNjE4Yy00ODk0LWIxNzktOGRhZTczZDgxMmUz/edit'>Google docs -&gt; Data management -&gt; CompletenessDwC -&gt; sam.dwccm-26</a></td>
</tr>

<tr>
<td valign='top'><b>Source code</b></td>
<td><a href='http://goo.gl/uOhTK'>http://goo.gl/uOhTK</a></td>
<td><a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam</a></td>
</tr>

<tr>
<td valign='top'><b>Usage doco</b></td>
<td><a href='http://goo.gl/9Ugfh'>http://goo.gl/9Ugfh</a></td>
<td><a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/sam%20cms%20doco.20130103.pdf'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/sam%20cms%20doco.20130103.pdf</a></td>
</tr>

<tr>
<td valign='top'><b>Final status report</b></td>
<td><a href=''></a></td>
<td><a href='http://goo.gl/x9Yo1'>Google docs ➢ Communications ➢ Data management ➢ Mobilisation reports</a> ➢ finalreport.sam.odt</td>
</tr>
<tr>
<td><a href=''></a></td>
<td>finalreport.sam.pdf (under the same directory)</td>
</tr>

</table>


## Behavioural diagrams ##

_From usage documentation https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/sam%20cms%20doco.20130103.pdf..._

There are five parts to the exporter:
  * the main script ([dwc\_spc.sh](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/dwc_spc.sh)),
  * the disciplines-list ([disciplines-list](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/disciplines-list)),
  * the sub-script ([dwc\_spsub.sh](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/dwc_spsub.sh)),
  * the data mapping scripts ([ozdc\_full.awk](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/ozdc_full.awk), [ozdc\_id.awk](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/ozdc_id.awk)), and
  * the update script (samupdate.sh).

### dwc\_spc.sh ###
The first export component is a bash shell script, dwc\_spc.sh, which is the entry point for running an
export – this script prepares the export directory, reads in disciplines-list and calls the sub-script dwcdm2dsx.sh
for each non-comment line (no leading #), bundles the export on completion and sends to specified servers using
sftp.

The second export component is the text file, disciplines-list, which controls the behaviour of the main
script dwdm2.sh. Disciplines matching the CatCollectionName field should be entered here, one per line.
Comment lines (beginning with #) and blank lines are ignored. Comment out disciplines to do a partial export. If
you delete or rename this file, dwc\_spc.sh will rebuild it from the database.
Note: this is a costly operation (roughly 2 hours) and no subsequent exports will occur, to allow for any unwanted
disciplines to be excluded by deletion or comment.

[![](http://ala-datamob.googlecode.com/svn/wiki/FcigDM/sam-dwc_spc.sh.png)](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/dwc_spc.sh)<br>
<i>Activity diagram for <a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/dwc_spc.sh'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/dwc_spc.sh</a></i>

<h3>dwc_spsub.sh</h3>
The third export component is a bash shell script, dwc_spsub.sh, which is called by dwc_spc.sh for<br>
each line in the disciplines-list, and handles exporting the full list of current id's, as well as the partial or full export<br>
depending. Scripts ozdc_full.awk and ozdc_id.awk are called by dwc_spsub.sh, and handle mapping between<br>
an emu export and a darwincore csv. The output file DISCIPLINE-dwcid.csv is converted by ozdc_id.awk while<br>
DISCIPLINE-dwcdata.csv is converted by ozdc_full.awk.<br>
<br>
<a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/dwc_spsub.sh'><img src='http://ala-datamob.googlecode.com/svn/wiki/FcigDM/sam-dwc_spsub.sh.png' /></a><br>
<i>Activity diagram for <a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/dwc_spsub.sh'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/dwc_spsub.sh</a></i>

<h3>ozdc_full.awk, ozdc_id.awk</h3>
The fourth export component are the awk scripts, ozdc_full.awk and ozdc_id.awk. These<br>
scripts handle the mapping between an emu export and a darwincore csv – they are called on by dwc_spsub.sh<br>
to convert data inline before output csv files are written by dwc_spc.sh.<br>
<br>
<a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/ozdc_full.awk'><img src='http://ala-datamob.googlecode.com/svn/wiki/FcigDM/sam-ozdc_full.awk.png' /></a><br>
<i>Activity diagram for <a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/ozdc_full.awk'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/ozdc_full.awk</a> and <a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/ozdc_id.awk'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/sam/ozdc_id.awk</a></i>
