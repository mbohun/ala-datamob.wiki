## Welcome ##
Welcome to the Atlas of Living Australia's data mobilisation portal.

Here you will find resources to help you share your data with everyone using the ALA along with any tools or code that we have developed, or others have shared with us, to do this.


## Data mobilisation ##
In short, _data mobilisation_ (DM) is used to refer to the standardised, automated migration of data to and from the Atlas, for the purposes of sharing and further data analysis. DM is distinct from the more [manual, adhoc methods of sharing data](http://www.ala.org.au/share/), or sharing data by default when using an Atlas [sub-system for data management](http://www.ala.org.au/tools-services/).

### Exporting from the data provider ###
Where an institution curates their data in systems as part of their own processes, they may then wish to share their data with the public through the ALA, or take advantage of some of the Atlas' systems to perform data analysis.

This organisation then hosts system code that automates (or makes repeatable) the translation of these data into a standard form (_e.g. [DarwinCore](DataStandardsDwC.md) or [HISPID](DataStandardsHISPID.md)_); this process pushes data to the Atlas periodically, or somehow makes them available for harvest on demand by any interested party. **Data mobilisation** is the term we use to describe this concept.

### Importing to the data provider ###
_Data repatriation_ can be considered the return and integration of any post-analysis or value-added data into a data provider's system boundary, to potentially improve data within their source systems. At least two distinct activities are represented by this concept and in both cases, it might be desirable for the source system to store or make available these efforts by their 'downstream' data consumers:
  1. value-added information associated with the data in the source system, but not specifically of the same type (class, form, schema, data standard …), and
  1. existing (changed) or new records of the same type found in the source system.


## Conceptual menu... ##
<table><tr><td>
<table><thead><th> Specific implementations of DM (coupled to their source systems) for <b><a href='FcigDM.md'>faunal collections</a></b> and <b><a href='HerbariaDM.md'>herbaria</a></b> </th></thead><tbody>
<tr><td> <b><a href='Status.md'>Status</a></b> of the partner institutions </td></tr>
<tr><td> Domain-specific data standards: <b><a href='DataStandardsDwC.md'>Darwincore</a></b> for faunal collections and <b><a href='DataStandardsHISPID.md'>HISPID</a></b> for herbaria </td></tr>
<tr><td> <b><a href='BioDomains.md'>Domains in biodiversity</a></b> - arbitrary boxing of groups (either core data-gathering or supplementary <i>aka derived,secondary,satellite,...</i> data-generating) </td></tr>
</td></tr></table></tbody></table>

<table><tr><td>
<table><thead><th> Relevant Atlas sub-systems, particularly the <b><a href='AtlasSubsysBiocache.md'>Biocache</a></b>, <b><a href='AtlasSubsysIngest.md'>Ingest</a></b> and <b><a href='AtlasSubsysQuality.md'>Quality</a></b> subsystems </th></thead><tbody>
</td></tr></table></tbody></table>

<table><tr><td>
<table><thead><th> <b><a href='DataClasses.md'>Classes of data</a></b> and how they surface in the Atlas] </th></thead><tbody>
<tr><td> <b><a href='RelatedRecords.md'>Identifying and communicating relationships</a></b> (derived collection items, inferred records, duplicates ...) </td></tr>
<tr><td> <b><a href='DataClassesSpatial.md'>Spatial data</a></b> and some of its considerations </td></tr>
</td></tr></table></tbody></table>

<table><tr><td>
<table><thead><th> A logical, more <b><a href='LogicalProcess.md'>abstract DM process</a></b> </th></thead><tbody>
<tr><td> <b><a href='http://code.google.com/p/ala-dataquality/wiki/CompletenessModel'>DM completeness</a></b> - external link (fitness for use, quality at source) </td></tr>
<tr><td> Algorithms, analyses, processes for DM </td></tr>
</td></tr></table></tbody></table>


## Hand over everything at once... ##
You can see all content (wiki, source-code, ...) through the googe: [http://code.google.com/p/ala-datamob/source/browse/#svn](http://code.google.com/p/ala-datamob/source/browse/#svn); the wiki only is found here: [http://code.google.com/p/ala-datamob/source/browse/#svn%2Fwiki](http://code.google.com/p/ala-datamob/source/browse/#svn%2Fwiki)

In addition to the above, you can take a local copy of all the content (except the DM completeness section) **by using the following svn url**:
  * https://ala-datamob.googlecode.com/svn (_note:_ if you are use tortoise svn then use this as the 'url of repository' when you 'svn checkout' - the absence of credentials gives you read-only access)
  * google help points you to '.../svn/trunk/' but this will only give you the code, not the contents of the wiki
  * if you need a good windows svn client, i recommend [tortoise svn - http://tortoisesvn.net/](http://tortoisesvn.net/)
  * more info for a command-line checkout is here: http://code.google.com/p/ala-datamob/source/checkout (_this assumes familiarity with your local instance of svn/git/..._)


## Contact us... ##
It's early days for this wiki; in time, things might evolve from a scantily clad jumble of notes - feel free to make comments through the wiki interface or directly... if you have any questions, please do not hesitate to contact us using the following (in order of preference):
  * [brynk.ala@gmail.com](mailto:brynk.ala@gmail.com?subject=data%20mobilisation%20wiki)
  * [data\_management@ala.org.au](mailto:data_management@ala.org.au?subject=data%20mobilisation%20wiki)
  * +61 2 6246 4463