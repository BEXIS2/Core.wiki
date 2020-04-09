# Examples

|Name|Regex|Examples| Results
|---|---|---|---|
First & Middle Name| ([A-Za-z]\*( \|-\|)[A-Za-z]\*[ ])  | Max-Max Mustermann, Max Max Mustermann, Max Mustermann, Musterman, Max Max  | Max-Max, Max Max, Max
LastName|([A-Za-z]\*$)\|([A-Za-z]\*,) | Max-Max Mustermann, Max Max Mustermann, Max Mustermann  | Mustermann
