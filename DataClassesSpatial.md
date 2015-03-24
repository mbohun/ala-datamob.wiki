# Introduction #
2013/14 - _i rescued this from the old sites portal, which is behind a closed door - maybe one day i'll revise it to read a little easier_

## Fundamentals of geospatial coordinates and datums ##
http://ala-datamob.googlecode.com/svn/wiki/02/0204%20ALAhandlingspatiallocationdata.pdf

## Regarding quality of coordinate locations ##
[DataClassesCoordinateQuality](DataClassesCoordinateQuality.md)

## Regarding coordinate conversions ##
[DataClassesCoordinateConversion#Conversion](DataClassesCoordinateConversion#Conversion.md)

## Regarding spatial generalisation (location blurring / obfuscation) ##
[DataClassesCoordinateConversion#Obfuscation](DataClassesCoordinateConversion#Obfuscation.md)


# "Spatial Data" distinction #
In the context of the Atlas there appear to be many forms of spatial data. Generally speaking, the notion relates a _fact_ to a point in space. The fact may be one of a number of concepts that _surface_ (_i.e._ appear, or are made accessible) in various sub-systems:

| **Context**               | **Fact type**                                      | **Notes** |
|:--------------------------|:---------------------------------------------------|:----------|
| Occurrence              | point-location                                   | specimen/species observation <p>see <a href='DataStandardsDwC.md'>darwincore</a> terms  <i>dwc.<a href='http://rs.tdwg.org/dwc/terms/#decimalLatitude'>decimalLatitude</a></i>, <i>dwc.<a href='http://rs.tdwg.org/dwc/terms/#decimalLongitude'>decimalLongitude</a></i> and associated metadata; <p>also, review <a href='DataClassesCoordinateQuality.md'>DataClassesCoordinateQuality</a> <br>
<tr><td> Site                    </td><td> point & radius, line, simple or complex boundary </td><td> collecting event <p>can be defined as lines, eg: a trawl, or specified as closed boundaries such as a paddock or catchment boundary <p><i>dwc.<a href='http://rs.tdwg.org/dwc/terms/#footprintWKT'>footprintWKT</a></i> <p><i>shape</i> data define boundaries and are more complex than simple points, or point & radius </td></tr>
<tr><td> Environmental (gridded) </td><td> sample at point <p>or more likely a <i>'smoothed'</i> or averaged value across a defined area </td><td> gridded data are usually (/can be) environmental properties within a particular space <p>properties might be 'rainfall for summer months' or 'primary soil classification' <p>the areas are usually normalised to allow easy comparison of variables between data sets (eg: grids of 1km<sup>2</sup> or 1 degree<sup>2</sup>), hence the name 'gridded' </td></tr>
<tr><td> Contextual (polygonal)  </td><td> simple or complex boundary                       </td><td> a defined area, and usually some sort of associated classification/value, stored against a specific property <p>eg: property='state/territory', value='NSW'; or <p><a href='http://spatial.ala.org.au/layers/more/lith_geologicalunitpolygons1m'>property='soil classification', value='Pfry'</a>; </td></tr>
<tr><td> Descriptive locations   </td><td> textual                                          </td><td> often found against specimen records as verbatim data/quality caveats, an example might be '13 mi NW dry ck' <p><i>dwc.<a href='http://rs.tdwg.org/dwc/terms/#verbatimLocality'>verbatimLocality</a></i> <p>may also be used as evidence to georeference or standardise locations </td></tr></tbody></table>

<h2>Occurrence</h2>

<h3>Key terminology</h3>
Coordinates (aka. <i>geocodes, latitude/longitude, lat/long, grid reference, ...</i>) - effectively an x,y pair<br>
<br>
<h3>Where data surface</h3>
as points in: biocache, spatial portal<br>
<br>
<h3>Where data come from</h3>


<h2>Site</h2>

<h3>Key terminology</h3>

<h3>Where data surface</h3>
as shapes in: biocache?, spatial portal<br>
<br>
<h3>Where data come from</h3>



<h2>Environmental (gridded)</h2>

<h3>Key terminology</h3>

<h3>Where data surface</h3>
'add to map->layers' in spatial portal, <p>biocache also stores a matrix of all environmental data at any given point - somewhat of an 'inverted index' for analysis purposes - visible as 'property-value' pairs within an occurrence record that has been ingested completely<br>
<br>
(section 'Environmental sampling for this location' at time of writing, example: <a href='http://biocache.ala.org.au/occurrences/2f2cb5b5-819b-4bd3-854b-59849cd13622'>http://biocache.ala.org.au/occurrences/2f2cb5b5-819b-4bd3-854b-59849cd13622</a>)<br>
<br>
<h3>Where data come from</h3>



<h2>Contextual (polygonal)</h2>

<h3>Key terminology</h3>

<h3>Where data surface</h3>
'add to map->areas' in spatial portal, <p>as for gridded environmental properties (samples), placement within areas/classifications are also stored against occurrences<br>
<br>
(section 'Additional political boundaries information' at time of writing, see previous biocache occurrence example)<br>
<br>
<h3>Where data come from</h3>


<h1>Other information</h1>
<h2>Regarding Lambert Conformal Conic projection (a grid projection in use in some? rural areas)</h2>
the extent to which this grid projection is used is currently not known - research continues to discover this information - no data sets have been encountered to date that use this form of projection.<br>
<br>
it is expected that the above logic (psuedo-code) and such will need to be modified to handle lcc if it proves to be widely used.<br>
<br>
it may be that the prototype mobilisation utility will wind up using the geotrans libraries to handle conversions in a more robust fashion, although my gut feeling at this stage is that the complexity is better handled here within ala servers (maybe called up as a web-service?); in any case the utility should include a switch to enter a test-mode, to ensure that the version of the geotrans native code library that winds up being installed can be accessed from the jvm & performs correct conversions:<br>
<ul><li><a href='http://earth-info.nga.mil/GandG/geotrans/index.html'>http://earth-info.nga.mil/GandG/geotrans/index.html</a>
</li><li><a href='http://www.google.com.au/search?hl=en&q=%22lambert+conformal+conic%22+data+samples+%2Bsite%3A.au&aq=f&aqi=&aql=&oq=&gs_rfai='>http://www.google.com.au/search?hl=en&amp;q=%22lambert+conformal+conic%22+data+samples+%2Bsite%3A.au&amp;aq=f&amp;aqi=&amp;aql=&amp;oq=&amp;gs_rfai=</a>