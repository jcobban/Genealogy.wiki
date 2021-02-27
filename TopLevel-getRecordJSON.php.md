Up: [Top Level Implementation](https://github.com/jcobban/Genealogy/wiki/Top-Level-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/getRecordJSON.php)

This script provides the ability for the dynamic code of any web page to obtain the contents of almost all of the records in the database provided by this site as a JavaScript Object Notation (JSON) document.

The user must be signed in as a user to use this feature.
The contents of the response to a request depends upon the level of
authorization of the requesting user.  In particular a requesting user
can only see information that the user is authorized to see.  For example
private information about an individual in the family tree is only visible
to members of that individual's family who have been granted that privilege.

The parameters are passed by `method=get` are:

| name    | description |
| ------- | ----------- |
| 'table'               | the name of the table to be read. If this is the only parameter specified then the script attempts to return the entire table. |
| 'id'                  | unique primary key value within the table |
| 'offset'		| starting offset within the set of results    |
| 'limit'		| maximum number of records to return    |
| other			| any field name within the table, e.g. surname    |


The parameters which must be specified to identify a specific record depend upon the table.

 | table		         | Content | keys    | 
 | ----------------------------- | ------- | ------- |
 | 'Addresses'			 | records representing a fully structured postal address.  For example this is used for the addresses of repositories. This table is implied if the `idar` parameter is specified.  For further information see [class Address](https://github.com/jcobban/Genealogy/wiki/class-Address)      | `id` or `idar`    |
 | 'Children'			 | records representing the relationship between a `Child` and a `Family`. See [class Child](https://github.com/jcobban/Genealogy/wiki/class-Child).     | `id`  or `idcr`   |
 | 'DontMergeEntries'		 | pairs of `Person`s who are not to be accidentally merged. See [class DontMergeEntry](https://github.com/jcobban/Genealogy/wiki/class-DontMergeEntry).     | `idirleft` and `idirright`    |
 | 'Events'			 | facts or events. See [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event).      | `id`  or `ider`   |
 | 'Header'			 | general information about the database. See [class FamilyTree](https://github.com/jcobban/Genealogy/wiki/class-FamilyTree).      | no parameters required |
 | 'Persons'			 | individuals in the family tree. See [class Person](https://github.com/jcobban/Genealogy/wiki/class-Person).      | `id`  or `idir`   |
 | 'Locations'			 | locations of facts or events. See [class Location](https://github.com/jcobban/Genealogy/wiki/class-Location).     | `id` or `idlr`    |
 | 'Families'			 | connect two spouses in a relationship. See [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family).     | `id` or `idmr`    |
 | 'PictureBases'		 |  records representing a folder on the Web which contains images.     | `id` or `idbp`    |
 | 'Pictures'			 | records representing images.  See [Picture](https://github.com/jcobban/Genealogy/wiki/class-Picture).    | `id` or `idbr`    | | 'Surnames'			 | a family name. See [class Surname](https://github.com/jcobban/Genealogy/wiki/class-Surname).     | `surname`    |
 | 'Names'			 | name by which a `Person` is known. See [class Name](https://github.com/jcobban/Genealogy/wiki/class-Source).      | `id` or `idnx`    |
 | 'Nicknames'			 | alternate spellings of given names for searching. See [class Nickname](https://github.com/jcobban/Genealogy/wiki/class-Nickname).      | `nickname`    |
 | 'Sources'			 |  source documents. See [class Source](https://github.com/jcobban/Genealogy/wiki/class-Source).      | `id` or `idsr`    |
 | 'Citations'			 | citations to source documents. See [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation).      | `id` or `idsx`    |
 | 'Temples'			 | LDS temples for sacraments. See [class Temple](https://github.com/jcobban/Genealogy/wiki/class-Temple).      | `id` or `idtr`    |
 | 'RemovedPersons'		 | no longer used keys of Persons      | `id` or `idxi`    |
 | 'RemovedFamilies'		 | no longer used keys of Fammilies      | `id` or `idxm`    |
 | 'Users'			 | registered contributors. See [class User](https://github.com/jcobban/Genealogy/wiki/class-User).     | `id` or `username`    |
 | 'Blogs'			 | messages. See [class Blog](https://github.com/jcobban/Genealogy/wiki/class-Blog).      | `bl_index`    |
 | 'MethodistBaptisms'		 | baptism transcriptions      | `id` or `idmb`    |
 | 'Births'			 | birth transcriptions      | `domain`, `year`, `regnum`    |
 | 'Deaths'			 | death transcriptions     | `domain`, `year`, `regnum`    |
 | 'Marriages'			 | marriage transcriptions      | `domain`, `year`, `regnum`    |
 | 'CountyMarriages'		 | marriage transcriptions      | `Domain`, `Volume`, `ReportNo`, `ItemNo`	|
 | 'CountyMarriageReports'	 | reports of marriage transcriptions     | `Domain`, `Volume`, `ReportNo`			 | 
 | 'Countries'			 | countries      | `code`    |
 | 'Domains'			 | sub-national administration unit     | `domain` and `language`   |
 | 'Counties'			 | counties within a Domain      | `domain`, `county`    |
 | 'Townships'			 | unit within a county      | `domain`, `county`, `code`    |
 | 'Censuses'			 | census enumeration      | `censusid`    |
 | 'Districts'			 | top level organization of census      | `censusid`, district    |
 | 'Subdistricts'		 | enumeration divisions      | `censusid`, `district`, `subdistrict`, `division`    |
 | 'Pages'			 | pages within a division     | `censusid`, `district`, `subdistrict`, `division`, `page`    |
 | 'Census.....'		 | individuals lines within a page     | `censusid`, `district`, `subdistrict`, `division`, `page`, `line`    |

If the request matches a single record, for example if the id parameter is specified, then the contents of that single record is presented as a JSON object:

`getRecordJSON.php?table=Domains&domain=CAON&language=en` returns

```
{
	"domain":	"CAON",
	"language":	"en",
	"name":	"Ontario",
	"resourcesurl":	"\/Ontario\/genOntario.php",
	"partof":	null
}
```

`getRecordJSON.php?table=Countries&id=US` displays the record for the United States of America.

```
{
	"code":	"US",
	"name":	"United States of America",
	"dialingcode":	1,
	"currency":	"USD"
}
```

If the request matches multiple records, but less than 100, all of the matching records are presented, identified by their unique key, and information about the table is also included.
For example:

`getRecordJSON.php?table=Pictures&idtype=0&idir=5` displays all pictures associated with individual 5.

`getRecordJSON.php?table=Counties&domain=USMI` displays all counties in Michigan.

```
{

"info": {	"table":	"Counties",
		"name":	"Counties",
		"prime":	["domain","code"],
		"srvmg":	false,
		"fldcount":	6,
		"order":	"Name",
		"classname":	"County",
		"initrow":	{"domain":"CAON","code":null,"name":"","startyear":1852,"endyear":9999},
		"query":	"SELECT * FROM Counties WHERE LOCATE('USMI', `domain`) > 0 ORDER BY Name",
		"count":	83
	},
"0":
    {
	"domain":	"USMI",
	"code":	"001",
	"name":	"Alcona",
	"startyear":	1852,
	"endyear":	9999
},
"1":
    {
	"domain":	"USMI",
	"code":	"003",
	"name":	"Alger",
	"startyear":	1852,
	"endyear":	9999
},
...
```

`getRecordJSON.php?table=Census1881&district=164&subdistrict=A&division=2&page=7` displays all of the transcribed lines from the identified page of the 1881 census of Canada.

```
{

"info": {		"table":	"Census1881",
		"name":	"Census1881",
		"prime":	["district","subdistrict","division","page","line"],
		"srvmg":	false,
		"fldcount":	7,
		"order":	"district,subdistrict,division,page,line",
		"classname":	"Census1881",
		"initrow":	{"province":"","district":0,"subdistrict":0,"division":"","page":0,"line":0,"family":1,"surname":"","surnamesoundex":"","givennames":"","sex":"?","age":"","byear":null,"binyear":"","bplace":"Ontario","religion":"","origin":"","occupation":"","mstat":"","remarks":"","school":"","deaf":"","blind":"","insane":"","idir":0},
		"query":	"SELECT * FROM Census1881 WHERE `district`=164 AND `subdistrict`='A' AND LOCATE(2, `division`) > 0 AND `page`=7 ORDER BY district,subdistrict,division,page,line",
		"count":	25
	},
"0":
    {
	"province":	"ON",
	"district":	164.0,
	"subdistrict":	"A",
	"division":	2,
	"page":	7,
	"line":	1,
	"family":	27,
	"surname":	"McMillan",
	"surnamesoundex":	"M254",
	"givennames":	"Catherine",
	"sex":	"F",
	"age":	46,
	"byear":	1834,
	"binyear":	"",
	"bplace":	"Ontario",
	"religion":	"Canada Presbyterian",
	"origin":	"Scotch",
	"occupation":	"",
	"mstat":	"M",
	"remarks":	"",
	"school":	"",
	"deaf":	"",
	"blind":	"",
	"insane":	"",
	"idir":	0
},
"1":
    {
	"province":	"ON",
	"district":	164.0,
	"subdistrict":	"A",
	"division":	2,
	"page":	7,
	"line":	2,
	"family":	27,
	"surname":	"McMillan",
	"surnamesoundex":	"M254",
	"givennames":	"Hugh",
	"sex":	"M",
	"age":	20,
...
```

Next: [getRecordXml.php](https://github.com/jcobban/Genealogy/wiki/TopLevel-getRecordXml.php)

