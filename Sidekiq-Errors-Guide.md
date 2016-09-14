## Possible error messages by Worker type:

### MultiresimagesBatchWorker: 
- "XML file does not exist"
- "Invalid VRA"
- "No accession"
- "Existing image found with this accession number: [accession number]"
- "Had a problem saving [tiff_file]: [error message]"

### AddInstitutionalCollectionWorker:
- "[Image pid] skipped because it is already governed by [target collection pid]"
- "[Image pid] skipped because it is no longer in DIL"

### RemoveInstitutionalCollectionImagesWorker
- "[Image pid] skipped because it's already in the target collection"
- "[Image pid] skipped because it's no longer in the current collection [current collection pid]"