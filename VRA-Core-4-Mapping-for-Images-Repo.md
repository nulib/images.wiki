
|Images Field Label|VRA Core Element|Required|Controlled Vocabulary|Faceted|Notes|
|-----------------|-----------------|--------|---------------------|-------|-----|
|_Title_|`vra:titleSet/vra:title[@pref="true"]`|**Yes**||No
|_Alternate Title_|`vra:titleSet/vra:title[@pref="false"]`|No||No
|_Relation_|`vra:relationSet/vra:relation[@pref="true" @type="imageOf" @relids={$PID}]`|**Yes**||No|System-supplied on creation.
|_Creator_|`vra:agentSet/vra:agent/vra:name[@type=" " @vocab=" " @refid " "]`|**Yes**|ULAN,LCNAF|**Yes**
||`vra:agentSet/vra:agent/vra:name/vra:role[@vocab="RDA"]`|No|RDA, Appendix I|No
||`vra:agentSet/vra:agent/vra:name/vra:attribution`|No||**Yes**|Shows in facet with the name
|_Date_|`vra:dateSet/vra:display`|**Yes**||**Yes**
||`vra:dateSet/vra:date/vra:type=" "/vra:earliestDate`|**Yes**|ISO 8601|No
||`vra:dateSet/vra:date/vra:type=" "/vra:latestDate`|No|ISO 8601|No
|_Style period_|`vra:stylePeriodSet/vr:stylePeriod[@vocab="" @refid=" "]`|No|AAT|**Yes**
|_Technique_|`vra:techniqueSet/vra:technique[@vocab="AAT" @refid=" "]`|No|AAT|**Yes**
|_Material_|`vra:materialSet/vra:material`|No||No
|_Measurements_|`vra:measurementsSet/vra:measurements`|No||No
|_Subject_|`vra:subjectSet/vra:display`|No||No|Strings in the record display
||`vra:subjectSet/vra:subject/vra:term[@type=" " vocab=" " refid=" "]`|No|FAST,LCSH,AAT|**Yes**|Populates the facet
|_Description_|`vra:descriptionSet/vra:description`|No||No
|_Inscription_|`vra:inscriptionSet/vra:inscription/vra:text`|No||No
|_Location_|`vra:locationSet/vra:location[@type='repository']/vra:name[@type='geographic']`|No||No|Location of repository
||`vra:locationSet/vra:location[@type='repository']/vra:name[@type='corporate']`|No||No|Name of repository
||`vra:locationSet/vra:location[@type='repository']/vra:name[@type='other']`|No||No|Used for Collection Name when needed
||`vra:locationSet/vra:location/vra:refid[@source="Voyager"]`|**Yes**||No|Used for ArtDB Voyager bib number. Can not be duplicated
||`vra:locationSet/vra:location/vra:refid[@source="Accession"]`|**Yes**||No|System-supplied on creation - taken from filename. Can not be duplicated
||`vra:locationSet/vra:location/vra:refid[@source="other"]`|No||No|Used for ALMA bib number
||`vra:locationSet/vra:location[@type="site"]/vra:name[@type"other"="Call number:{ }"]`|No||No|Used for Call number from ALMA
|_Identifier_|`vra:locationSet/vra:location/vra:refid[@source='DIL']`|**Yes**||No|System-supplied on creation
|_Source_|`vra:sourceSet/vra:source/vra:name`|No||No
|_Rights_|`vra:rightsSet/vra:rights[@type=" "]`|No||No|@type=copyrighted, publicDomain, undetermined, other
||`vra:rightsSet/vra:rights/vra:rightsHolder`|No||No
||`vra:rightsSet/vra:rights/vra:text`|No||No|Used for Access restrictions
||`vra:rightsSet/vra:rights/vra:text href=" "`|No|rightsstatements.org|No|Used for Copyright link to rightsstatements.org determination
|_Worktype_|`vra:worktypeSet/vra:worktype`[@vocab=" " @refid=" "]|No|AAT|**Yes**
|_Textref_|`vra:textrefSet/vra:textref`|No||No|**NEEDS INVESTIGATION IS THIS USED?**
|_Cultural Context_|**NOT USED**
|_Edition_|**NOT USED**


