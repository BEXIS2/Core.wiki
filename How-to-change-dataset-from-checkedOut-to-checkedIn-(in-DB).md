## CheckedOut to CheckedIn
1. **Important**: **_Do not_** change or delete directly in the database **_without a current backup_**!
2. **Important**: Depending on the reason for checkedOut either keep the new dataset version or delete it.
3. **Important**: Check if data has been uploaded!

# Checks

_Data uploaded_
* get latest datasetVersion-ID  
`SELECT max(id) FROM public.datasetversions WHERE datasetref = 'your dataset-ID';`

* Check if data has been uploaded  
`SELECT * FROM public.datatuples WHERE datasetversionref = datasetVersion-ID`

If the SELECT gives a result, data has been uploaded. 


# Keep Dataset version

_Table Datasets_
* Set status to „2“
* remove name from “checkoutuser”

_Table Datasetversions_
* Filter by Dataset ID:
`SELECT * FROM public.datasetversions WHERE datasetref = 'dataset-ID' ORDER BY id DESC;`
* Set status 2

# Delete Dataset version

Check if data has been uploaded (see above).  

If data has been uploaded, the question is, if the latest upload created new versions of existing data (append or edit?). If yes, removing versions will be a difficult task. If no, then the data tuples need to be deleted. Please speak to the BEXIS2 developers first about it.

If no data has been uploaded:  

_Table datasets_ 
* Set status to „2“
* remove name from “checkoutuser”

_Table datasetversions_ 
* Filter by Dataset ID:
`SELECT * FROM datasetversions WHERE datasetref = 'dataset-ID' ORDER BY id DESC;`

_Table contentdescriptors (necessary if files have been uploaded in a previous step)_
* `SELECT * FROM contentdescriptors WHERE datasetversionref in (newestest / 2nd newested dataset version-ID)`
	If content is identical, delete all entries referring to the newest datasetversion ID

_Table datasetversions_ 
* Filter by Dataset ID:
`SELECT * FROM datasetversions WHERE datasetref = 'dataset-ID' ORDER BY id DESC;`
* Delete newest datasetversion (status 1)
* Set status 2 to the new newest Version





