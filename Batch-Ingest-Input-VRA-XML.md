The Images application's Batch Ingest interface accepts valid VRA XML (Strict) as input, one xml file accompanying each corresponding tif file. 

* Restricted: [https://www.loc.gov/standards/vracore/vra-strict.xsd](https://www.loc.gov/standards/vracore/vra-strict.xsd)
* Unrestricted: [https://www.loc.gov/standards/vracore/vra.xsd](https://www.loc.gov/standards/vracore/vra.xsd)

In addition to a valid VRA document, the Images application is expecting certain elements to be present or not present which are not part requirements of the VRA schema. This page is an attempt to document what those expectations are, and to give an explanation of how the supplied VRA XML is validated for errors, and then transformed by the Images application to produce the VRA datastreams (image and work) that exist in Fedora.

A good starting place to produce the input file is by using the [minimal XML from Menu](#minimal-vra-from-menu) (below) which that application sends to the Images application.

In some cases, it may work perfectly to include extra elements or remove an element not required in the VRA schema. But unless a case has been specifically tested and known to work, it should not be assumed that it will be handled as expected by the Images application, and could result in compromised data. If you are using untested element additions or subtractions always check the resulting _VRA XML file in Fedora_ for problems.

## Minimal VRA (from Menu)
```
<?xml version="1.0" encoding="utf-8"?>
<vra:vra xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:fn="http://www.w3.org/2005/xpath-functions"
    xmlns:vra="http://www.vraweb.org/vracore4.htm"
    xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
    xsi:schemaLocation="http://www.vraweb.org/vracore4.htm http://www.loc.gov/standards/vracore/vra-strict.xsd">
   <vra:image>

      <!--Agents-->
       <vra:agentSet>
         <vra:agent>
            <vra:name type="personal" vocab="lcnaf"></vra:name>
            <vra:attribution/>
            <vra:role vocab="RDA"/>
         </vra:agent>
      </vra:agentSet>

      <!--Cultural Context-->
      <vra:culturalContextSet>
         <vra:culturalContext/>
      </vra:culturalContextSet>

      <!--Dates-->
      <vra:dateSet>
         <vra:display/>
         <vra:date type="creation">
            <vra:earliestDate></vra:earliestDate>
         </vra:date>
      </vra:dateSet>

      <!--Description-->
      <vra:descriptionSet>
         <vra:description></vra:description>
      </vra:descriptionSet>

      <!--Inscription-->
      <vra:inscriptionSet>
         <vra:inscription>
            <vra:text></vra:text>
         </vra:inscription>
      </vra:inscriptionSet>

      <!--Location-->
      <vra:locationSet>
         <vra:location type="creation">
            <vra:name type="geographic"></vra:name>
         </vra:location>
         <vra:location type="repository">
            <vra:name type="geographic"></vra:name>
         </vra:location>
         <vra:location>
            <vra:refid source="DIL"></vra:refid>
            <vra:refid source="Accession"></vra:refid>
         </vra:location>
      </vra:locationSet>

      <!--Materials-->
      <vra:materialSet>
         <vra:material></vra:material>
      </vra:materialSet>

      <!--Measurements-->
      <vra:measurementsSet>
         <vra:measurements></vra:measurements>
      </vra:measurementsSet>

      <!--Relation-->
      <vra:relationSet>
         <vra:relation pref="true" type="imageOf" relids=""/>
      </vra:relationSet>

      <!--Rights-->
      <vra:rightsSet>
         <vra:rights>
            <vra:rightsHolder></vra:rightsHolder>
            <vra:text></vra:text>
         </vra:rights>
      </vra:rightsSet>

      <!-- Source -->
      <vra:sourceSet>
         <vra:source/>
      </vra:sourceSet>

      <!--Style Period-->
      <vra:stylePeriodSet>
         <vra:stylePeriod/>
      </vra:stylePeriodSet>

      <!--Subjects-->
      <vra:subjectSet>
         <vra:display></vra:display>
         <vra:subject>
            <vra:term type="geographicPlace" vocab="lcnaf"></vra:term>
         </vra:subject>
         <vra:subject>
            <vra:term type="personalName" vocab="lcnaf"></vra:term>
         </vra:subject>
         <vra:subject>
            <vra:term type="personalName" vocab="lcnaf"></vra:term>
         </vra:subject>
         <vra:subject>
            <vra:term type="otherTopic"></vra:term>
         </vra:subject>
         <vra:subject>
            <vra:term type="descriptiveTopic" vocab="lcsh"></vra:term>
         </vra:subject>
      </vra:subjectSet>

      <!--Technique-->
      <vra:techniqueSet>
         <vra:technique/>
      </vra:techniqueSet>

      <!--Textref-->
      <vra:textrefSet>
         <vra:textref/>
      </vra:textrefSet>

      <!-- Titles -->
      <vra:titleSet>
         <vra:title pref="true"></vra:title>
      </vra:titleSet>

      <!--Work Type-->
      <vra:worktypeSet>
         <vra:worktype></vra:worktype>
      </vra:worktypeSet>
   </vra:image>
   <vra:work/>
</vra:vra>
```

## Additional XML Requirements
 
* Must contain Accession number in locationSet
```
<vra:location>
    <vra:refid source="Accession"></vra:refid>
</vra:location>
```
* Must contain relationSet
```
<vra:relationSet>
   <vra:relation pref="true" type="imageOf" relids=""/>
</vra:relationSet>
```
* Display elements 
  * (new with [issue #350](https://github.com/nulib/images/issues/350)) A display element for each set can be provided, if it is not provided or it is empty, one will be generated according to the transformation rules described in the [next section](#xml-transformations-applied-by-batch-ingest). This applies to all sets with the exception of:
    * locationSet - will error if display is provided,  (-- or it will once [issue #350](https://github.com/nulib/images/issues/350) is fixed, currently it will create a duplicate display element which is invalid VRA.)
    * subjectSet - display will not be generated by Images
    * dateSet - display will not be generated by Images

## Validations applied by Batch Ingest

**Validations on whole batch** - if found, these appear as an error messages displayed by the Images application, and the batch is not processed.

* Job number entered must match an existing directory name (Error displayed: "invalid_job_number: ")
* checks that filenames only contain word characters ([a-zA-Z0-9_]) plus the file extension (Error displayed "invalid_file_names: ")
* validates each xml file agaisnt the [XSD](https://www.loc.gov/standards/vracore/vra-strict.xsd) (Error displayed: "vra_errors: ")
* checks for a .tif file match for each .xml file (matches by file basename w/out extension) (Error displayed: "match_errors: ")
* checks for a .xml file match for each .tif file (matches by file basename w/out extension) (Error displayed: "match_errors: ")

**Validations on each tif** - these errors raised individually for each image as the batch is being processed - (so these messages would be seen in Sidekiq)

* Checks for .xml file with matching name to the .tif file (Error: 'XML file does not exist')
* Checks for accession number by looking in `xml.xpath("//vra:refid[@source=\"Accession\"]")` (Error: 'No accession'
* Validates VRA against [XSD](https://www.loc.gov/standards/vracore/vra-strict.xsd) (Error: 'Invalid VRA')
* Checks for existing image (or work) with same accession number (Error: 'Existing image found with this accession number: ')

**Required fields/content validations**  - Images does not validate any element for content. (Note the difference from Menu, which requires content in certain fields: creation date, agent name, title)


## XML Transformations applied by Batch Ingest

The VRA XML file does not pass through the Images application unaltered, it is transformed by the application to create the VRA datastream that exists in Fedora. The XML is also copied, and the copy is further transformed to create a Work record and the VRAWork datastream in Fedora. This is an overview of this process.

**1. Creates display Elements for Sets**

* First, removes all blank display nodes in sets (not yet implemented, will fix issue #350)
  * Skips the set if it is a dateSet, subjectSet, or locationSet. Also the skips set if set's child nodes contain a display node(not yet implemented, part of [issue #350](https://github.com/nulib/images/issues/350)).
    * For each set, grab content of _all child text nodes_
      * if agentSet
        * First, join each agent's non-blank child text nodes with commas (,) - (ex: name, culture, attribution...) and then join the agent nodes with semicolon (;)
      * if descriptionSet
        * delete `notes` nodes, then join non-blank child nodes with semicolon (;)
      * if rightsSet
        * for all child rights nodes - grab all non-blank child nodes except rightsHolder nodes, (compact) and join with semicolon (;)
      * for all other sets
        * join all non-blank child text nodes with semicolon (;)
* Adds locationSet display element
  * For all children of each locationSet 
    * if `<vra:refid source="Voyager"/>` add (concatenate with semicolon) "Voyager:#{child.text}" to locationSet display
    * if `<vra:refid source="Accession"/>` add (concatenate with semicolon) "Accession:#{child.text}" to locationSet display
    * else add (concatenate with semicolon) text content of child to locationSet display

**2. Add Empty Work Element**

* if there is a work element present in the input file, it is removed

**3. Add the image's new pid to VRA**

* set the refid attribute of /vra:vra/vra:image to the new pid
* add the pid to the locationset /vra:vra/vra:image/vra:locationSet/vra:location/vra:refid[@source='DIL'] ( TODO: double check code - that the source=DIL will be added if missing from batch xml?)
* add the pid to the locationset display. Concatenates with semicolon: "; DIL:_pid_ ; Digital Image Library"

**4. Create the VRA work**

* creates the VRA work
  * mint new pid for the work
  * copies VRA XML from image record. Then makes these changes:
    * adds 'hasImage' relationship to the work
    * updates refid /vra:vra/vra:work[@refid] to work's pid
    * update relationSet to have relation to the image (imageIs)
    * validate work's VRA agaisnt schema, but ignores the errors related to the colon in our id's (ex: "inu:dil") (not working, will be fixed with [issue #350](https://github.com/nulib/images/issues/350) )
* update the /vra:vra/vra:work id and refid in the image VRA to the work's pid 
* update the '/vra:vra/vra:image/vra:relationSet/vra:relation in the image VRA to point to the new associated work

**5. Re-validate VRA**

* At this point the application re-validates the transformed VRA against the [XSD](https://www.loc.gov/standards/vracore/vra-strict.xsd) (not working, will be fixed with [issue #350](https://github.com/nulib/images/issues/350) )

**6. Update Image's relationSet**

* set relationSet relation_preferred content to preferred title, and relationSet display to preferred title (from titleSet). Example 
```
<vra:relationSet>
<vra:display>MATCH WITH INVENTORY</vra:display>
<vra:relation pref="true" type="imageOf" relids="inu:dil-1de2a02a-1c80-4017-aa97-555a255ba8e0">MATCH WITH INVENTORY</vra:relation>
</vra:relationSet>
```

## Errors Produced

| Error Message | Cause         |
| ------------- | ------------- |
| `not an image type`  | `xpath("/vra:vra/vra:image")` is not present. This will occur if, for example, a "/vra:vra/vra:work" record is accidentally used.  |
| `XML file does not exist` | No .xml file found with name matching the .tif file |
| `No accession` | Accession number not found in `xml.xpath("//vra:refid[@source=\"Accession\"]")` |
| `Existing image found with this accession number: ` | Image (or work) found with same accession number        |
| `Had a problem saving #{tiff_file}: #{e.message}` | Catch all for many errors that could occur during the datastream creation and image copying/moving. The specific error message should give more indication. |
| `Invalid VRA` | The VRA in input file does not validate against the [XSD](https://www.loc.gov/standards/vracore/vra-strict.xsd) | 
| `The resulting VRA Work datastream does not validate. Validation error...` (coming with [issue #350](https://github.com/nulib/images/issues/350))| The transformed Work XML does not validate against the [XSD](https://www.loc.gov/standards/vracore/vra-strict.xsd) |
| `The resulting VRA image datastream does not validate. Validation error...` (coming with [issue #350](https://github.com/nulib/images/issues/350)) |  The transformed Image XML does not validate against the [XSD](https://www.loc.gov/standards/vracore/vra-strict.xsd) |
| `NoMethodError: undefined method 'set_attribute' for nil:NilClass` | One possible cause is not including the relationSet |

## Gotchas/Known Issues

* VRA Work record created during failed batch ingest (in specific cases) is not removed from the Images application. Upon retrying the import, the error `Existing image found with this accession number...` will be seen. This is due to the orphaned _work_ record. (will be fixed with [issue #347](https://github.com/nulib/images/issues/347) )
* Sometimes the subsequent errors seen in Sidekiq on retries will not be the same as the initial error and not be reflective of the initial problem.





