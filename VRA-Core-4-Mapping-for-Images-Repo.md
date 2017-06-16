
|Images Field Label|VRA Core Element|Required|Faceted|Obligation|Controlled Vocabulary|Notes|
|-----------------|-----------------|--------|-------|----------|---------------------|-----|
|_Title_|`vra:titleSet/vra:title[@pref="true"]`|**MUST**|No|{1,n}||
|_Alternate Title_|`vra:titleSet/vra:title[@pref="false"]`|MAY|No|{0,n}||
|_Relation_|`vra:relationSet/vra:relation[@pref="true" @type="imageOf" @relids={$PID}]`|**MUST**|No|{1}||System-supplied on creation
|_Creator_|`vra:agentSet/vra:agent/vra:name[@type=" " @vocab=" " @refid " "]`|**MUST**|**Yes**|{1,n}|ULAN,LCNAF|
||`vra:agentSet/vra:agent/vra:name/vra:role[@vocab="RDA"]`|MAY|No|{0,n}|RDA, Appendix I
||`vra:agentSet/vra:agent/vra:name/vra:attribution`|MAY|**Yes**|{0,n}||Shows in facet with the name
|_Date_|`vra:dateSet/vra:display`|**MUST**|**Yes**|{1,n}||
||`vra:dateSet/vra:date/vra:type=" "/vra:earliestDate`|**MUST**|No|{1,n}|ISO 8601|
||`vra:dateSet/vra:date/vra:type=" "/vra:latestDate`|MAY|No|{0,n}|ISO 8601|
|_Style period_|`vra:stylePeriodSet/vr:stylePeriod[@vocab="" @refid=" "]`|MAY|**Yes**|{0,n}|AAT|
|_Technique_|`vra:techniqueSet/vra:technique[@vocab="AAT" @refid=" "]`|MAY|**Yes**|{0,n}|AAT|
|_Material_|`vra:materialSet/vra:material`|MAY|No|{0,n}
|_Measurements_|`vra:measurementsSet/vra:measurements`|MAY|No|{0,n}
|_Subject_|`vra:subjectSet/vra:display`|MAY|No|{0,n}||Strings in the record display
||`vra:subjectSet/vra:subject/vra:term[@type=" " vocab=" " refid=" "]`|MAY|**Yes**|{0,n}|FAST,LCSH,AAT|Populates the facet
|_Description_|`vra:descriptionSet/vra:description`|SHOULD|No|{0,n}||Usually at least the Job number
|_Inscription_|`vra:inscriptionSet/vra:inscription/vra:text`|MAY|No|{0,n}
|_Location_|`vra:locationSet/vra:location[@type='repository']/vra:name[@type='geographic']`|SHOULD|No|{0,n}||Location of repository
||`vra:locationSet/vra:location[@type='repository']/vra:name[@type='corporate']`|SHOULD|No|{0,n}||Name of repository
||`vra:locationSet/vra:location[@type='repository']/vra:name[@type='other']`|SHOULD|No|{0,n}||Used for Collection Name when needed
||`vra:locationSet/vra:location/vra:refid[@source="Voyager"]`|**MUST**|No|{1}||Used for ArtDB Voyager bib number 
||`vra:locationSet/vra:location/vra:refid[@source="Accession"]`|**MUST**|No|{1}||System-supplied on creation, based on filename 
||`vra:locationSet/vra:location/vra:refid[@source="other"]`|MAY|No|{0,n}||Used for ALMA bib number
||`vra:locationSet/vra:location[@type="site"]/vra:name[@type"other"="Call number:{ }"]`|MAY|No|{0,n}||Used for Call number from ALMA
|_Identifier_|`vra:locationSet/vra:location/vra:refid[@source='DIL']`|**MUST**|No|{1}||PID, system-supplied on creation
|_Source_|`vra:sourceSet/vra:source/vra:name`|MAY|No|{0,n}|
|_Rights_|`vra:rightsSet/vra:rights[@type=" "]`|SHOULD|No|{0,n}||@type=copyrighted, publicDomain, undetermined, other
||`vra:rightsSet/vra:rights/vra:rightsHolder`|MAY|No|{0,n}|
||`vra:rightsSet/vra:rights/vra:text`|SHOULD|No|{0,n}||Used for Access restrictions
||`vra:rightsSet/vra:rights/vra:text href=" "`|SHOULD|No|{0,n}|rightsstatements.org|Used for Copyright link to rightsstatements.org determination
|_Worktype_|`vra:worktypeSet/vra:worktype[@vocab=" " @refid=" "]`|SHOULD|**Yes**|{1}|AAT|
|_Textref_|`vra:textrefSet/vra:textref`|MAY|No|{0,n}||**NEEDS INVESTIGATION IS THIS USED?**
|_Cultural Context_|**NOT USED**
|_Edition_|**NOT USED**


