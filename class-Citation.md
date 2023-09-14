
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Citation table (`Citations` or `tblSX`).  Each entry in this table contains a description of citation to a master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) document.

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Citation.inc)


## Fields
This record presents the following fields:

| field name             | description                               | synonyms      |
| ---------------------- | ----------------------------------------- | ------------- |
| 'idsx'                 | unique numeric identifier of this Citation |               |
| 'idsr'                 | unique numeric identifier of instance of [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) |           |
| 'idime'                | unique numeric identifier of instance of [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) describing the fact or event documented by this Citation | 'idir', 'idmr', 'ider', 'idcr', 'idnx'|
| 'type'                 | type.  See the STYPE constants below.     |               |
| 'srcdetail'            | citation reference, for example page number text | 'detail'      |
| 'srcprintdetail'       | if 1 print `srcdetail`                    | 'printdetail' |
| 'srcdettext'           | text from the original document           | 'dettext'     |
| 'srcprinttext'         | if 1 print `srcdettext`                   | 'printtext'   |
| 'srcdetnote'           | comments about the citation               | 'detnote'     |
| 'srcprintnote'         | if 1 print `srcdetnote`                   | 'printnote'   |
| 'srcprint'             | if 1 include this citation in reports     | 'print'       |
| 'srcsurety'            | confidence level, see the SURETY constants | 'surety'  |
| 'enteredsd'            | entered date yyyymmdd                     |           |
| 'enteredd'             | entered date internal representation      |           |
| 'filingref'            | user filing reference                     |           |
| 'order'                | sort order                                |           |
| 'used'                 | 1 if used                                 |           |
| 'verified'             | 1 if verified                             |           |
| 'content'              | content text                              |           |
| 'srcname'              | name from master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) | |
| 'srctitle'             | title from master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) | |
| 'idst'                 | source type from master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) | |
| 'srcauthor'            | author from master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) | |
| 'srcpubl'              | publisher from master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) | |
| 'srctext'              | text from master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) | |
| 'psrctext'             | print text? from master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) | |
| 'fsrctext'             | footnote text? from master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) | |
| 'srcnote'              | notes from master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) | |
| 'psrcnote'             | print notes? from master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) | |
| 'fsrcnote'             | footnote notes from master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) | |
| 'srccallnum'           | call number in repository from master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) | |
| 'srctag'               | tagged? from master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) | |
| 'srcexclude'           | exclude from reports from master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) | |
| 'idar'                 | numeric identifier of repository from master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) | |
| 'idar2'                | numeric identifier of additional repository from master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) | |


## Constants
This class defines the following constants which indicate the type of fact or event that the Citation
documents:

| Constant Name                         | Description              | Value | Class |
| ------------------------------------- | ------------------------ | ----- | ----- |
| Citation::STYPE_UNSPECIFIED		| unspecified              |  0 | [Person](https://github.com/jcobban/Genealogy/wiki/class-Person) |
| Citation::STYPE_NAME			| name                     |  1 | Person |
| Citation::STYPE_BIRTH			| birth                    |  2 | Person |
| Citation::STYPE_CHRISTEN		| christen                 |  3 | Person |
| Citation::STYPE_DEATH			| death                    |  4 | Person |
| Citation::STYPE_BURIED		| buried                   |  5 | Person |
| Citation::STYPE_NOTESGENERAL		| general notes            |  6 | Person |
| Citation::STYPE_NOTESRESEARCH		| research notes           |  7 | Person |
| Citation::STYPE_NOTESMEDICAL		| medical notes            |  8 | Person |
| Citation::STYPE_DEATHCAUSE		| Cause of Death           |  9 | Person |
| Citation::STYPE_LDSB			| Baptism                  | 15 | Person |
| Citation::STYPE_LDSE			| Endowment                | 16 | Person |
| Citation::STYPE_LDSC			| Confirmation             | 26 | Person |
| Citation::STYPE_LDSI			| Initiatory               | 27 | Person |
| Citation::STYPE_ALTNAME		| alternate name           | 10 | [Name](https://github.com/jcobban/Genealogy/wiki/class-Name) |
| Citation::STYPE_CHILDSTATUS	        | Child Status             | 11 | [Child](https://github.com/jcobban/Genealogy/wiki/class-Child) |
| Citation::STYPE_CPRELDAD	        | Relationship to Father   | 12 | Child |
| Citation::STYPE_CPRELMOM	        | Relationship to Mother   | 13 | Child |
| Citation::STYPE_LDSP		        | Sealed to Parents        | 17 | Child |
| Citation::STYPE_LDSS		        | Sealed to Spouse         | 18 | [Family](https://github.com/jcobban/Genealogy/wiki/class-Family) |
| Citation::STYPE_NEVERMARRIED	        | This individual never married  | 19 | Family |
| Citation::STYPE_MAR		        | Marriage	           | 20 | Family |
| Citation::STYPE_MARNOTE		| Marriage Note            | 21 | Family |
| Citation::STYPE_MARNEVER	        | Never Married	           | 22 | Family |
| Citation::STYPE_MARNOKIDS	        | This couple had no children | 23 | Family |
| Citation::STYPE_MAREND		| Marriage ended           | 24 | Family |
| Citation::STYPE_EVENT		        | Event on a [Person](https://github.com/jcobban/Genealogy/wiki/class-Person)        | 30 | [Event](https://github.com/jcobban/Genealogy/wiki/class-Event) |
| Citation::STYPE_MAREVENT	        | Event on a [Family](https://github.com/jcobban/Genealogy/wiki/class-Family) relationship  | 31 | Event |
| Citation::STYPE_CHILDEVENT	        | Event on the relationship between a [Child](https://github.com/jcobban/Genealogy/wiki/class-Child) and parents | 32 | Event |
| Citation::STYPE_TODO		        | To-Do                    | 40 | [ToDo](https://github.com/jcobban/Genealogy/wiki/class-ToDo) |
|                                       | Confidence levels        |    |
| Citation::SURETY_CONVINCING		| Convincing Evidence      |  4 |
| Citation::SURETY_ALMOSTCERTAIN	| Almost Certain Conclusion |  3 |
| Citation::SURETY_PROBABLE		| Probable Conclusion      |  2 |
| Citation::SURETY_MARGINAL		| Marginal Evidence        |  1 |
| Citation::SURETY_UNDECIDED		| Have not decided yet     |  0 |


### Table of Contents
* [new Citation($parms)](https://github.com/jcobban/Genealogy/wiki/new-Citation)
* [$citation->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Citation::get)
* [$citation->getIdsx()](https://github.com/jcobban/Genealogy/wiki/Citation::getIdsx)
* [$citation->getIdsr()](https://github.com/jcobban/Genealogy/wiki/Citation::getIdsr)
* [$citation->getIdime()](https://github.com/jcobban/Genealogy/wiki/Citation::getIdime)
* [$citation->getCitType()](https://github.com/jcobban/Genealogy/wiki/Citation::getCitType)
* [$citation->getCitTypeText()](https://github.com/jcobban/Genealogy/wiki/Citation::getCitTypeText)
* [$citation->getDetail()](https://github.com/jcobban/Genealogy/wiki/Citation::getDetail)
* [$citation->getPage()](https://github.com/jcobban/Genealogy/wiki/Citation::getPage)
* [$citation->getDetailText()](https://github.com/jcobban/Genealogy/wiki/Citation::getDetailText)
* [$citation->getDetailNote()](https://github.com/jcobban/Genealogy/wiki/Citation::getDetailNote)
* [$citation->getOrder()](https://github.com/jcobban/Genealogy/wiki/Citation::getOrder)
* [$citation->getSurety()](https://github.com/jcobban/Genealogy/wiki/Citation::getSurety)
* [$citation->getRecord()](https://github.com/jcobban/Genealogy/wiki/Citation::getRecord)
* [$citation->getRecordType()](https://github.com/jcobban/Genealogy/wiki/Citation::getRecordType)
* [$citation->getPerson()](https://github.com/jcobban/Genealogy/wiki/Citation::getPerson)
* [$citation->getSource()](https://github.com/jcobban/Genealogy/wiki/Citation::getSource)
* [$citation->getDate()](https://github.com/jcobban/Genealogy/wiki/Citation::getDate)
* [$citation->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Citation::set)
* [$citation->toHTML($lang)](https://github.com/jcobban/Genealogy/wiki/Citation::toHTML)
* [$citation::$intType](https://github.com/jcobban/Genealogy/wiki/Citation::$intType)
* [$citation::$recType](https://github.com/jcobban/Genealogy/wiki/Citation::$recType)



Next: [new Citation($parms)](https://github.com/jcobban/Genealogy/wiki/new-Citation)

