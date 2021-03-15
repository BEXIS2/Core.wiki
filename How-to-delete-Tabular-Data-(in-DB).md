## Delete Tabular Data
1. **Important**: **_Do not_** change or delete directly in the database **_without a current backup_**!
2. **Important**: Only works for **all** uploads **or** the **first and only** upload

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

