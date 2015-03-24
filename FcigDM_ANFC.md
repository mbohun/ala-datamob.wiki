# Australian National Fish Collection: primary collection management system darwincore export #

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
<td><a href='http://goo.gl/XfgHU'>http://goo.gl/XfgHU</a></td>
<td><a href='FcigDM_ANFC'>FcigDM_ANFC</a></td>
</tr>

<tr>
<td valign='top'><b>Source data system</b></td>
<td cellpadding='0'>

<table><thead><th> Collection management software </th><th> bespoke </th></thead><tbody>
<tr><td> Database backend </td><td> texpress </td></tr>
<tr><td> Exporter's execution environment </td><td> ?sh (linux command shell) </td></tr>
<tr><td> Adhoc query </td><td>  </td></tr>
<tr><td> Bulk export method </td><td>  </td></tr>
<tr><td> Schema reporting </td><td>  </td></tr>
<tr><td> <a href='DataStandardsDwC'>DwC</a> mapping </td><td> perl script </td></tr>
<tr><td> Compression, transmission </td><td> gzip, sftp to upload.ala.org.au </td></tr></tbody></table>

</td>
</tr>


<tr>
<td valign='top'><b>Output data</b></td>
<td><a href='DataStandardsDwC'>Darwincore csv (simple-dwc) format</a> with non-standard FCIG extensions<br>
<br>
<table><thead><th> institutionCode </th><th> "CSIRO" </th></thead><tbody>
<tr><td> dcterms:type </td><td> "PhysicalObject" </td></tr>
<tr><td> basisOfRecord </td><td> "PreservedSpecimen" </td></tr></tbody></table>

Data availability:<br>
<table><thead><th> ANFC data before export </th><th>  </th></thead><tbody>
<tr><td> ANFC data at export </td><td> not generally available - contact data manager </td></tr>
<tr><td> ANFC data after atlas (biocache) ingest </td><td> <a href='http://biocache.ala.org.au/occurrences/search?fq=data_resource_uid:dr349#'>http://goo.gl/Rh3Je</a> </td></tr></tbody></table>

</td>
</tr>


<tr>
<td valign='top'><b><a href='https://github.com/AtlasOfLivingAustralia/ala-dataquality/wiki/CompletenessModel'>Completeness model</a></b></td>
<td><a href='http://goo.gl/Yv6k9'>http://goo.gl/Yv6k9</a></td>
<td><a href='https://docs.google.com/folder/d/0ByNWJFdh4pHZZTExOTU5ZTMtNjE4Yy00ODk0LWIxNzktOGRhZTczZDgxMmUz/edit'>Google docs -&gt; Data management -&gt; CompletenessDwC -&gt; anfc.dwccm.26</a></td>
</tr>

<tr>
<td valign='top'><b>Source code</b></td>
<td><a href='http://goo.gl/yzV59'>http://goo.gl/yzV59</a></td>
<td><a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc</a></td>
</tr>

<a href='Hidden comment: 
<!--tr>
<td valign="top">*Usage doco*

Unknown end tag for </td>


<td>[http://goo.gl/Cn4H6]

Unknown end tag for </td>


<td>[https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc/anfc%20cms%20doco.20130103.pdf]

Unknown end tag for </td>




Unknown end tag for </tr-->


<!--tr>
<td valign="top" rowspan="2">*Final status report*

Unknown end tag for </td>


<td>[]

Unknown end tag for </td>


<td>[http://goo.gl/x9Yo1 Google docs ➢ Communications ➢ Data management ➢ Mobilisation reports] ➢ N/A

Unknown end tag for </td>




Unknown end tag for </tr>


<tr>
<td>[]

Unknown end tag for </td>


<td>N/A (under the same directory)

Unknown end tag for </td>




Unknown end tag for </tr-->


'></a><br>
<br>
</table>


## Behaviour ##

There are three parts to the mapping:
  * the main script ([anfc\_dwc.run.pl](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc/anfc_dwc.run.pl)),
  * main mapping script ([anfc\_dwc.map.pl](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc/anfc_dwc.map.pl)),
  * country/state/ocean values mapping ([anfc\_dwc.map-cntryocn.pl](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc/anfc_dwc.map-cntryocn.pl)).

This document doesn't cover (_refer to the data manager_):
  * method used to extract data from the _texpress_ database
  * method used to send data to the atlas

### anfc\_dwc.run.pl ###
The first export component is a perl script, anfc\_dwc.run.pl, which is the entry point for mapping a previously generated
report to the [simple-dwc](DataStandardsDwC) format – this script takes instruction through the command line for various
input/output options:
```
usage: anfc_dwc.run.pl <IN> <OUT> <ERROR> <LOG>
 - all 4 arguments:  input file (or 'STDIN'), output file (or 'STDOUT'), error file, log file
 - 3 arguments:      input file, output file, error file (run log to stdout)
 - 2 arguments:      input file, output file (errors stderr, run log to stdout)
 - 1 argument:       input file (output stdout, errors stderr, no run log)
 - no arguments:     (input stdin, output stdout, errors stderr, no run log)
```

After establishing a valid environment it reads from the input stream and expects to find a header row followed by data rows. The field delimiter is defined in the script variable `$reDelim` (currently the sequence `+|` "plus pipe") and is used by the perl `split()` function to separate rows into fields for processing in the mapping scripts.

Each row is mapped individually, as it is encountered in the source file, via the `map_record()` function defined in _anfc\_dwc.map.pl_. Mapping results - stored in a temporary variable `@arr_output` - are printed to the output stream (if possible) and any warnings or errors encountered during the mapping are stored in the `%hErrors` buffer. Under successful conditions the script also prints periodically to the log stream, with any error rows being specifically marked as well. At the end of input processing, the contents of the error buffer are flushed to the error stream in a structured format.

[![](http://ala-datamob.googlecode.com/svn/wiki/FcigDM/anfc_dwc.run.png)](https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc/anfc_dwc.run.pl)<br>
<i>Activity diagram for <a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc/anfc_dwc.run.pl'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc/anfc_dwc.run.pl</a></i>

<h3>anfc_dwc.map.pl</h3>
This script defines the logic to transform ANFC source data to the target model; <code>map_dwc_header()</code> and <code>map_record()</code> are called by <i>anfc_dwc.run.pl</i>; the other functions - <code>map_coords()</code>, <code>dPrecisionDDM()</code>, <code>isNum()</code> and <code>sConvertDDM()</code> - are helpers.<br>
<br>
<h4>map_dwc_header()</h4>
This function is called by <i>anfc_dwc.run.pl</i> to establish the output darwincore terms and their order in the output file. Results are stored in a hash <code>%hDwcHdrInd</code> (defined in <i>anfc_dwc.run.pl</i>) which is passed to <code>map_record()</code> every time it is called. This allows <code>map_record()</code> to store output values in corresponding indices without knowing the order in which darwincore terms appear in the output file.<br>
<br>
<b>Important note:</b> any new dwc terms being added and referenced in mapping functions must be placed in here also, otherwise output behaviour is undefined. Also, the order in which dwc terms appear in the output can be affected by adjusting <code>map_dwc_header()</code> code.<br>
<br>
<h4>map_record()</h4>
This function is called by <i>anfc_dwc.run.pl</i> for each valid data row. All of the system-specific logic for converting ANFC source data to simple-dwc should live here, or in helper functions called by <code>map_record()</code>.<br>
<br>
<a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc/anfc_dwc.map.pl'><img src='http://ala-datamob.googlecode.com/svn/wiki/FcigDM/anfc_dwc.map.png' /></a><br>
<i>Activity diagram for <a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc/anfc_dwc.map.pl'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc/anfc_dwc.map.pl</a></i> <code>map_record()</code> <i>function</i>

Details on the steps in the previous diagram correspond with activity in <i>anfc_dwc.map.pl</i>:<br>
<ul><li>5.1 - map constants and 1:1 fields -<br>
<ul><li>dwc.typestatus, (dwc.typename, dwc.typeauthor, dwc.typeyear)<br>
</li><li>dwc.basisOfRecord, dcterms:type<br>
</li><li>dcterms:rightsHolder, dwc.institutionCode, dwc.collectionId<br>
</li><li>dwc.occurrenceStatus<br>
</li><li>dwc.family, dwc.genus, dwc.specificEpithet, dwc.infraspecificName, dwc.scientificName<br>
</li><li>dwc.minimumdepth, dwc.maximumdepth</li></ul></li></ul>

<ul><li>5.2 - map <code>dwc.country</code>, <code>dwc.stateProvince</code>, <code>dwc.waterBody</code> and <code>dwc.verbatimLocality</code>:<br>    (see <i>anfc_dwc.map-cntryocn.pl</i> for <code>map_find_*</code>)<br>
<ul><li>if country doesn't equal 'yes', 'no' or 'unknown'<br>
<ol><li>warning is logged<br>
</li><li><code>dwc.verbatimLocality</code>, <code>dwc.country</code>, <code>dwc.stateProvince</code> and <code>dwc.waterBody</code> unpopulated<br>
</li></ol></li><li>if country equals 'yes' :<br>
<ol><li><code>dwc.country</code> set to 'Australia'<br>
</li><li>test state_territory against <code>map_find_state()</code>: success to <code>dwc.stateProvince</code>
</li><li><code>dwc.verbatimLocality</code> populated with source data<br>
</li><li><code>dwc.waterBody</code> unpopulated<br>
</li></ol></li><li>if country equals 'no' :<br>
<ol><li>test state_territory against <code>map_find_country()</code>: success to <code>dwc.country</code>
</li><li>otherwise, test state_territory against <code>map_find_ocean()</code>: success to <code>dwc.waterBody</code>
</li><li>otherwise, warning is logged<br>
</li><li><code>dwc.verbatimLocality</code> populated with source data<br>
</li><li><code>dwc.stateProvince</code> unpopulated<br>
</li></ol></li><li>if country equals 'unknown' :<br>
<ol><li>test state_territory against <code>map_find_ocean()</code>: success to <code>dwc.waterBody</code>
</li><li><code>dwc.verbatimLocality</code> populated with source data<br>
</li><li><code>dwc.country</code> and <code>dwc.stateProvince</code> unpopulated</li></ol></li></ul></li></ul>

<ul><li>5.3 - map <code>dwc.catalogNumber</code>, <code>dwc.otherCatalogNumbers</code>, <code>dwc.occurrenceId</code>, <code>dcterms:modified</code> and <code>dwc.verbatimModified</code>, <code>dwc.eventDate</code> and <code>dwc.verbatimEventDate</code></li></ul>

<ul><li>5.4 - see <code>map_coords()</code></li></ul>


<h4>map_coords()</h4>
Called from <code>map_record()</code> to handle populating -<br>
<ul><li><code>dwc.decimalLatitude</code>, <code>dwc.decimalLongitude</code>
</li><li><code>dwc.footprintWKT</code>
</li><li><code>dwc.coordinatePrecision</code>
</li><li><b>note:</b> <code>dwc.verbatimLatitude</code> and <code>dwc.verbatimLongitude</code> are populated with source data by <code>map_record()</code> regardless of result</li></ul>

<a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc/anfc_dwc.map.pl'><img src='http://ala-datamob.googlecode.com/svn/wiki/FcigDM/anfc_dwc.map.coords.png' /></a><br>
<i>Activity diagram for <a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc/anfc_dwc.map.pl'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc/anfc_dwc.map.pl</a></i> <code>map_coords()</code> <i>function</i>

<h3>anfc_dwc.map-cntryocn.pl</h3>
The third export component is a perl script that validates potential<br>
<code>dwc.country</code>, <code>dwc.stateProvince</code>, <code>dwc.waterBody</code> and <code>dwc.verbatimLocality</code>
values, converting them to new values if required. This function has been separated<br>
for ease of update and to help improve readability within <i>anfc_dwc.map.pl</i>.<br>
<br>
Functions <code>map_find_country()</code>, <code>map_find_ocean()</code> and <code>map_find_state()</code> are called all from<br>
<code>map_record()</code> (defined in <i>anfc_dwc.map.pl</i>) during a broader validation routine described previously.<br>
<br>
Value mappings found in this script indicate a valid source-value, and if requred, dictate a new<br>
target value. If new candidate source values are required for these target fields then this script<br>
should be updated to reflect the new values, however, if new logic is required to determine <i>how</i>
values are populated, the reader is referred back to<br>
<i><a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc/anfc_dwc.map.pl'>anfc_dwc.map.pl</a></i>.<br>
<br>
<br>
<h3>Pentaho ktr usage documentation</h3>
<i><b>Older pentaho transformation</b> used to prototype the mapping to simple-dwc <a href='https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc/anfc%20cms%20doco.20130103.pdf'>https://github.com/AtlasOfLivingAustralia/ala-datamob/tree/master/biodomains/fcig-ozcam/anfc/anfc%20cms%20doco.20130103.pdf</a>...</i>
