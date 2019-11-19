Up: [Top Level Implementation](https://github.com/jcobban/Genealogy/wiki/Top-Level-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/getRecordJson.php)

This script provides the ability for the dynamic code of any web page to obtain the contents of almost all of the records in the database provided by this site.

The parameters are passed by `method=get` are:

| name | description |
| ---- | ----------- |
| table | the name of the table to be read.  |

The parameters which must be specified to identify a specific record depend upon the table.

 | table		     | keys    | 
 | ------------------------- | ------- |
 | 'Addresses'			 | 'id'    |
 | 'PictureBases'		 | 'id'    |
 | 'Pictures'			 | 'id'    |
 | 'ChildParentRels'		 | 'id'    |
 | 'Children'			 | 'id'    |
 | 'DontMergeEntries'		 | 'idirleft' and 'idirright'    |
 | 'Events'			 | 'id'    |
 | 'Bookmarks'			 | 'id'    |
 | 'HistoryList'		 | 'id'    |
 | 'Header'			 | no parameters required |
 | 'Persons'			 | 'id'    |
 | 'Locations'			 | 'id'    |
 | 'Families'			 | 'id'    |
 | 'Surnames'			 | 'surname'    |
 | 'Names'			 | 'id'    |
 | 'Nicknames'			 | 'id'    |
 | 'SurnameList'		 | 'id'    |
 | 'Sources'			 | 'id'    |
 | 'Citations'			 | 'id'    |
 | 'ToDoCategories'		 | 'id'    |
 | 'ToDoEntries'		 | 'id'    |
 | 'ToDoLocalities'		 | 'id'    |
 | 'Temples'			 | 'id'    |
 | 'RemovedPersons'		 | 'id'    |
 | 'RemovedFamilies'		 | 'id'    |
 | 'Users'			 | 'id'    |
 | 'Blogs'			 | 'id'    |
 | 'MethodistBaptisms'		 | 'id'    |
 | 'Births'			 | 'domain', 'year', 'regnum'    |
 | 'Deaths'			 | 'domain', 'year', 'regnum'    |
 | 'Marriages'			 | 'domain', 'year', 'regnum'    |
 | 'CountyMarriages'		 | 'Domain', 'Volume', 'ReportNo', 'ItemNo'	|
 | 'CountyMarriageReports'	 | 'Domain', 'Volume', 'ReportNo'			 | 
 | 'Counties'			 | 'domain', 'county'    |
 | 'Townships'			 | 'domain', 'county', 'code'    |

For some tables if the lowest level identifier is omitted then the output will include all of the records at that level.

Next: [getRecordXml.php](https://github.com/jcobban/Genealogy/wiki/TopLevel-getRecordXml.php)

