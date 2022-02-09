## Delete Tabular Data
1. **Important**: **_Do not_** change or delete directly in the database **_without a current backup_**!
2. **Important**: Only works for **all** uploads **or** the **first and only** upload

# 0. Move to trash
* ensure a _trash_ dataset id exists (e.g. create a dataset with ID 1, without any dataset versions)
* ensure to empty the trash regularly (1b)

_Table datasetversions_
* Filter by datasetref (dataset ID)
* Search for dataset versions related to data upload (column m_comment: Data)
* Change datasetref to _trash_ id
* Set the status of the new latest version from 0 to 2

_Materialized Views_
* Search for associated View: Drop / Delete 


# 1a. Delete data _first and only_

_Table datasetversions_
* Select datasetversion id related to data upload

_Table datatuples_
* Select affected entries based on datasetversion ID  `SELECT * FROM public.datatuples WHERE datasetversionref = '1462'`
* Delete affected entries

_Materialized view_
* Delete related materialized view

# 1b. Delete data _all_
_Table datasetversions_
* Select all datasetversion ids related to all data upload/update
* Delete affected entries

_Table datatupleverions_
* Select affected entries based on datasetversion ID  `SELECT * FROM public.datatuples WHERE datasetversionref = '1462'`
* Check if results is as expected
* Delete affected entries
* Set the status of the new latest version from 0 to 2

_Table datatuples_
* Select affected entries based on datasetversion ID and check if it fits `SELECT * FROM public.datatuples WHERE datasetversionref = '1462'`
* Check if results is as expected
* Delete affected entries

_Materialized view_
* Delete related materialized view

# 2. Delete dataset version(s)
* Decide if the version info should / can be kept or should be deleted
  * Keep: Be aware, that going back in history will show an empty result for the version related to the upload
  * Remove: follow instruction delete metadata version (https://github.com/BEXIS2/Core/wiki/How-to-delete-a-Metadata-version-(in-DB))


