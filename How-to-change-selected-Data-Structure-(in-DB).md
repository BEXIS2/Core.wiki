# Change Data structure

1. **Important**: **_Do not_** change or delete directly in the database **_without a current backup_**!

## Data structure not in use
_Table datasets_
* change ID in column datastructureref

## Data structure already in use (file)
_Table datasets_
* change ID in column datastructureref

## Data structure already in use (tabular data)
* create a new data structure which is identical in the column names, position and data types

_Table variables/missingvalues_
* Select used missing values for old and new datastructure

`SELECT * FROM public.variables LEFT JOIN missingvalues on variables.ID = variableref WHERE datastructureref = '1286'`

`SELECT * FROM public.variables LEFT JOIN missingvalues on variables.ID = variableref WHERE datastructureref = '1287'`
* Compare result, if not equal update table missing values

_Table datasets_
* change ID in column datastructureref
* delete old data structure

_Update Materialized View_
* Delete related materialized view
* Click on "sync" under _Manage Datasets_ to create a new view referencing the new variable Ids