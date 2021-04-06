# Change unit in a data structure
1. **Important**: **_Do not_** change or delete directly in the database **_without a current backup_**!


## Change UNIT
_Table datasets_
* Search for data structure ID: `SELECT * FROM public.datasets WHERE id = '30948'`

_Table variables_
* Filter by data structure: `SELECT * FROM public.variables WHERE datastructureref = '1329' `
* Change ID under _unitref_ (You can search for the new ID on the page: _Manage Units_



