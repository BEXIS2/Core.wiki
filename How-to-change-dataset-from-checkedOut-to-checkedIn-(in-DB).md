## CheckedOut to CheckedIn
1. **Important**: **_Do not_** change or delete directly in the database **_without a current backup_**!
2. **Important**: Depending on the reason for checkedOut either keep the new dataset version or delete it.

# Keep Dataset version

_Table Datasets_
* Set status to „2“
* remove name from “checkoutuser”

_Table Datasetversions_
* Filter by Dataset ID:
`SELECT * FROM public.datasetversions WHERE datasetref = '2349' ORDER BY id DESC;`
* Set status 2

# Delete Dataset version

_Table datasets_ 
* Set status to „2“
* remove name from “checkoutuser”

_Table datasetversions_ 
* Filter by Dataset ID:
`SELECT * FROM datasetversions WHERE datasetref = '2349' ORDER BY id DESC;`

_Table contentdescriptors (necessary if files have been uploaded in a previous step)_
* `SELECT * FROM contentdescriptors WHERE datasetversionref in (newestest / 2nd newested datsetversion ID)`
	If content is identical, delete all entries referring to the newest datasetversion id

_Table datasetversions_ 
* Filter by Dataset ID:
`SELECT * FROM datasetversions WHERE datasetref = '2349' ORDER BY id DESC;`
* Delete newest datasetversion (status 1)
* Set status 2 to the new newest Version



