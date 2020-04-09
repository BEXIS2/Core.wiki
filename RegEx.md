# Examples

|Get Or Validate|Regex|Examples| Results
|---|---|---|---|
First & Middle Name| ([A-Za-z]\*( \|-\|)[A-Za-z]\*[ ])  | Max-Max Mustermann, Max Max Mustermann, Max Mustermann, Musterman, Max Max  | Max-Max, Max Max, Max
LastName|([A-Za-z]\*$)\|([A-Za-z]\*,) | Max-Max Mustermann, Max Max Mustermann, Max Mustermann  | Mustermann
EMAIL address | ^[-a-z0-9~!$%^&\*_=+}{\\'?]+(\.[-a-z0-9~!$%^&\*_=+}{\\'?]+)\*@([a-z0-9_][-a-z0-9_]\*(\\.[-a-z0-9_]+)\*\\.(aero\|arpa\|biz\|com\|coop\|edu\|gov\|info\|int\|mil\|museum\|name\|net\|org\|pro\|travel\|mobi\|[a-z][a-z])\|([0-9]{1,3}\\.[0-9]{1,3}\\.[0-9]{1,3}\\.[0-9]{1,3}))(:[0-9]{1,5})?$ | [1] max.musterman@vorlage.com [2] maxmustermann | [1] valid [2] not valid

# Links

* [https://www.freeformatter.com/regex-tester.html](https://www.freeformatter.com/regex-tester.html)
* [https://regexr.com/](https://regexr.com/)
