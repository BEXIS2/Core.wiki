# Delete duplicates
1. **Important**: **_Do not_** change or delete directly in the database **_without a current backup_**!
2. **Important**: Only delete new added tuples (not changed once!)

## Check for Duplicates
* Use BEXIS API DataQualityOut: GET /api/DataQuality/{id}
* Look for an identical variable combination

_Table mvDATSETID_
* Search for affected IDs based an identical variable combination
* collect always highest ID

_Table datatuples_
* Delete collected IDs 

_Update materialized view_
* Click on "snyc" under _Manage Datasets_
