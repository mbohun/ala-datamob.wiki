## Introduction ##

This is not an attempt to document the ingest sub-system - merely a pointer to the code base, along with high-level descriptions (based on the understanding of someone who hasn't developed or used these tools, merely relied on their outcomes)


## The overall data provision process ##

This wiki page is concerned only with the **`*`bold steps in the process** applied to occurrence records; preliminary steps are included for context:
  1. data provider and the atlas establish new system account, creating a new data resource for each discrete source-system, eg: a collection's specimen-record management system, or species profile database ... http://collections.ala.org.au/datasets
  1. the atlas generates a SFTP upload account on the upload server
  1. **`*`data provider generates an export in [simple-dwc](DataStandardsDwC.md) csv format**
  1. **`*`data provider uploads the compressed export**
  1. **`*`ingest subsystem periodically checks the sftp server for new files**
  1. **`*`a new file is found, downloaded, unpacked and a record loading process triggered**
  1. _(note: planned behaviour only at feb 2013)_ **`*`a log of the overall ingest process is left on the sftp server**

### Requirements for data files presented to ingest ###
This document lives at: http://goo.gl/qzioQ or ‘Automated ingest: file naming conventions’ under <br>
Google docs➢Communications➢Data management➢<a href='http://goo.gl/bJfJr'>Mobilisation - public</a>

<h3>Loading into the Biocache</h3>
Records are loaded into the biocache per each data resource<br>
<ol><li>a search for an existing record,<br>
</li><li>an attempt to match a taxon,<br>
</li><li><a href='AtlasSubsysQuality.md'>a series of quality-tests</a>,<br>
</li><li>a test for taxonomic sensitivity against state and commonwealth legislation, and<br>
</li><li>a search for duplicate or associate records.</li></ol>


<h2>More detail</h2>

<ul><li>google code project <a href='http://code.google.com/p/ala-portal/source/browse/#svn%2Ftrunk%2Fbiocache-store%2Fsrc%2Fmain%2Fscala%2Fau%2Forg%2Fala%2Fbiocache'>ala-portal</a>, rooted at the ingest (importer) source-code<br>
</li><li>the main entrypoint for loading new records for a data resource, <a href='http://code.google.com/p/ala-portal/source/browse/trunk/biocache-store/src/main/scala/au/org/ala/biocache/dataimport.scala'>dataimport.scala</a>
</li><li>... <b>put more stuff here about ingest</b>