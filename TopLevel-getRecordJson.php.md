Up: [Top Level Implementation](https://github.com/jcobban/Genealogy/wiki/Top-Level-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/getRecordJson.php)

This script provides the ability for the dynamic code of any web page to obtain the contents of almost all of the records in the database provided by this site as a JSON document.

The user must be signed in as a user to use this feature.
The contents of the response to a request depends upon the level of
authorization of the requesting user.  In particular a requesting user
can only see information that the user is authorized to see.  For example
private information about an individual in the family tree is only visible
to members of that individual's family who have been granted that privilege.

The parameters are passed by `method=get` are:

| name    | description |
| ------- | ----------- |
| 'table'               | the name of the table to be read.  |
| 'id'                  | unique key of auto-increment table |
| 'domain'	        | default 'CAON'  |
| 'year'	        | registration year    |
| 'number'	        | registration number within the year    |
| 'county'	        | county abbreviation    |
| 'townshipcode         | abbreviation           |
| 'townshipname         | full name              |
| 'volume'		| volume number for vital statistics    |
| 'reportno'		| report number within volume of county marriage    |
| 'reports'		|    |
| 'itemno'		| item within a county marriage report    |
| 'iduser'		| key of Users table    |
| 'idblog'		| key of Blogs table    |
| 'censusid'            | identifier of a census, usually country code plus enumeration year |
| 'district'            | numeric district within census |
| 'subdistrict'         | sub-district within district |
| 'division'            | enumeration division if required |
| 'page'                | page number |
| 'line'                | line number within page |
| 'offset'		| starting offset in results    |
| 'limit'		| max number of records to return    |
| other			| field name within database, e.g. surname    |


The parameters which must be specified to identify a specific record depend upon the table.

 | table		         | Content | keys    | 
 | ----------------------------- | ------- | ------- |
 | 'Addresses'			 | records representing a fully structured postal address.  For example this is used for the addresses of repositories. This table is implied if the `idar` parameter is specified.  For further information see [class Address](https://github.com/jcobban/Genealogy/wiki/class-Address)      | `id` or `idar`    |
 | 'PictureBases'		 |  records representing a folder on the Web which contains images.     | `id` or `idbp`    |
 | 'Pictures'			 | records representing images.  See [Picture](https://github.com/jcobban/Genealogy/wiki/class-Picture).    | `id` or `idbr`    |
 | 'Children'			 | records representing the relationship between a `Child` and a `Family`. See [Child](https://github.com/jcobban/Genealogy/wiki/class-Child).     | `id`  or `idcr`   |
 | 'DontMergeEntries'		 | pairs of `Person`s who are not to be accidentally merged. See [DontMergeEntry](https://github.com/jcobban/Genealogy/wiki/class-DontMergeEntry).     | `idirleft` and `idirright`    |
 | 'Events'			 | facts or events. See [Event](https://github.com/jcobban/Genealogy/wiki/class-Event).      | `id`  or `ider`   |
 | 'Header'			 | general information about the database. See [Header](https://github.com/jcobban/Genealogy/wiki/class-Header).      | no parameters required |
 | 'Persons'			 | individuals in the family tree. [Person](https://github.com/jcobban/Genealogy/wiki/class-Person).      | `id`  or `idir`   |
 | 'Locations'			 | locations of facts or events. See [Location](https://github.com/jcobban/Genealogy/wiki/class-Location).     | `id` or `idlr`    |
 | 'Families'			 | connect two spouses in a relationship. See [Family](https://github.com/jcobban/Genealogy/wiki/class-Family).     | `id` or `idmr`    |
 | 'Surnames'			 | a family name. See [Surname](https://github.com/jcobban/Genealogy/wiki/class-Surname).     | `surname`    |
 | 'Names'			 | name by which a `Person` is known. See [Name](https://github.com/jcobban/Genealogy/wiki/class-Source).      | `id` or `idnx`    |
 | 'Nicknames'			 | alternate spellings of given names for searching. See [class Nickname](https://github.com/jcobban/Genealogy/wiki/class-Nickname).      | `nickname`    |
 | 'Sources'			 |  source documents. See [class Source](https://github.com/jcobban/Genealogy/wiki/class-Source).      | `id` or `idsr`    |
 | 'Citations'			 | citations to source documents. See [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation).      | `id` or `idsx`    |
 | 'Temples'			 | LDS temples for sacraments      | `id` or `idtr`    |
 | 'RemovedPersons'		 | no longer used keys of Persons      | `id` or `idxi`    |
 | 'RemovedFamilies'		 | no longer used keys of Fammilies      | `id` or `idxm`    |
 | 'Users'			 | registered contributors     | `id` or `username`    |
 | 'Blogs'			 | messages      | `bl_index`    |
 | 'MethodistBaptisms'		 | baptism transcriptions      | `id` or `idmb`    |
 | 'Births'			 | birth transcriptions      | `domain`, `year`, `regnum`    |
 | 'Deaths'			 | death transcriptions     | `domain`, `year`, `regnum`    |
 | 'Marriages'			 | marriage transcriptions      | `domain`, `year`, `regnum`    |
 | 'CountyMarriages'		 | marriage transcriptions      | `Domain`, `Volume`, `ReportNo`, `ItemNo`	|
 | 'CountyMarriageReports'	 | reports of marriage transcriptions     | `Domain`, `Volume`, `ReportNo`			 | 
 | 'Countries'			 | countries      | `code`    |
 | 'Domains'			 | sub-national administration unit     | `domain`    |
 | 'Counties'			 | counties within a Domain      | `domain`, `county`    |
 | 'Townships'			 | unit within a county      | `domain`, `county`, `code`    |
 | 'Censuses'			 | census enumeration      | `censusid`    |
 | 'Districts'			 | top level organization of census      | `censusid`, district    |
 | 'Subdistricts'		 | enumeration divisions      | `censusid`, `district`, `subdistrict`, `division`    |
 | 'Pages'			 | pages within a division     | `censusid`, `district`, `subdistrict`, `division`, `page`    |
 | 'Census.....'		 | individuals lines within a page     | `censusid`, `district`, `subdistrict`, `division`, `page`, `line`    |



For some tables if the lowest level identifier is omitted then the output will include all of the records at that level.

For example:

`getRecordJson.php?table=Pictures&idtype=0&idir=5` displays all pictures associated with individual 5.

`getRecordJson.php?table=Counties&domain=USMI` displays all counties in Michigan.

`getRecordJson.php?table=Census1881&district=59&subdistrict=A&division=2&page=7` displays all of the transcribed lines from the identified page of the 1881 census of Canada.

Next: [getRecordXml.php](https://github.com/jcobban/Genealogy/wiki/TopLevel-getRecordXml.php)

