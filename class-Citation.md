
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Citation table (`Citations` or `tblSX`).  Each entry in this table contains a description of citation to a master [Source](https://github.com/jcobban/Genealogy/wiki/class-Source) document.

## Fields
This record presents the following fields:

| field name             | description             | synonyms  |
| ---------------------- | ----------------------- | --------- |
| 'idsx'                 | numeric identifier of this Citation |           |
| 'idsr'                 | numeric identifier of [Source](https://github.com/jcobban/Genealogy/wiki/class-Source)                 |           |
| 'idime'                | numeric identifier of [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) describing the fact or event documented by this Citation | 'idir', 'idmr', 'ider', 'idcr', 'idnx'|
| 'type'                 | type                    |           |
| 'srcdetail'            | detail                  | 'detail'  |
| 'srcprintdetail'       | print detail?           | 'printdetail' |
| 'srcdettext'           | det text                | 'dettext' |
| 'srcprinttext'         | print text?             | 'printtext' |
| 'srcdetnote'           | det note                | 'detnote' |
| 'srcprintnote'         | print note?             | 'printnote' |
| 'srcprint'             | print?                  | 'print'   |
| 'srcsurety'            | surety                  | 'surety'  |
| 'enteredsd'            | entered date yyyymmdd   |           |
| 'enteredd'             | entered date internal   |           |
| 'filingref'            | filing ref              |           |
| 'order'                | order                   |           |
| 'used'                 | used?                   |           |
| 'verified'             | verified?               |           |
| 'content'              | content                 |           |
| 'override'             | override                |           |
| 'overridefootnote'     | override footnote?      |           |
| 'overridesubsequent'   | override subsequent?    |           |
| 'overridebibliography' | override bibliography?  |           |
| 'srcname'              | name from master Source | |
| 'srctitle'             | title from master Source | |
| 'idst'                 | source type from master Source | |
| 'srcauthor'            | author from master Source | |
| 'srcpubl'              | publisher from master Source | |
| 'srctext'              | text from master Source | |
| 'psrctext'             | print text? from master Source | |
| 'fsrctext'             | footnote text? from master Source | |
| 'srcnote'              | notes from master Source | |
| 'psrcnote'             | print notes? from master Source | |
| 'fsrcnote'             | footnote notes from master Source | |
| 'srccallnum'           | call number in repository from master Source | |
| 'srctag'               | tagged? from master Source | |
| 'srcexclude'           | exclude from reports from master Source | |
| 'idar'                 | numeric identifier of repository from master Source | |
| 'idar2'                | numeric identifier of additional repository from master Source | |
| 'enteredsd'            | date entered yyyymmdd from master Source | |
| 'enteredd'             | date entered internal encoding from master Source | |
| 'filingref'            | filing ref from master Source | |
| 'used'                 | used? from master Source | |
| 'published'            | published? from master Source | |
| 'verified'             | verified? from master Source | |
| 'srcmpub'              | mpub from master Source | |
| 'srcrollnum'           | roll number from master Source | |
| 'templateid'           | templateid from master Source | |
| 'contents'             | contents from master Source | |
| 'usestandard'          | uses standard template from master Source | |
| 'bibliography'         | include in bibliography from master Source | |

## Constants
This class defines the following constants which indicate the type of fact or event that the Citation
documents:

| Constant Name                         | Description | Value | Class |
| ------------------------------------- | ----------- | ----- | ----- |
| Citation::STYPE_UNSPECIFIED		| unspecified      | 0 | [Person](https://github.com/jcobban/Genealogy/wiki/class-Person) |
| Citation::STYPE_NAME			| name             | 1 | Person |
| Citation::STYPE_BIRTH			| birth            | 2 | Person |
| Citation::STYPE_CHRISTEN		    | christen         | 3 | Person |
| Citation::STYPE_DEATH			    | death            | 4 | Person |
| Citation::STYPE_BURIED		    | buried           | 5 | Person |
| Citation::STYPE_NOTESGENERAL		| general notes    | 6 | Person |
| Citation::STYPE_NOTESRESEARCH		| research notes   | 7 | Person |
| Citation::STYPE_NOTESMEDICAL		| medical notes    | 8 | Person |
| Citation::STYPE_DEATHCAUSE		| deathcause       | 9 | Person |
| Citation::STYPE_LDSB			    | Baptism          | 15 | Person |
| Citation::STYPE_LDSE				| Endowment        | 16 | Person |
| Citation::STYPE_LDSC				| Confirmation     | 26 | Person |
| Citation::STYPE_LDSI				| Initiatory       | 27 | Person |
| Citation::STYPE_ALTNAME			| alternate name   | 10 | [Name](https://github.com/jcobban/Genealogy/wiki/class-Name) |
| Citation::STYPE_CHILDSTATUS	    | Child Status     | 11 | [Child](https://github.com/jcobban/Genealogy/wiki/class-Child) |
| Citation::STYPE_CPRELDAD	        | Relationship to Father | 12 | Child |
| Citation::STYPE_CPRELMOM	        | Relationship to Mother | 13 | Child |
| Citation::STYPE_LDSP		        | Sealed to Parents | 17 | Child |
| Citation::STYPE_LDSS		        | Sealed to Spouse | 18 | [Family](https://github.com/jcobban/Genealogy/wiki/class-Family) |
| Citation::STYPE_NEVERMARRIED	    | This individual never married  | 19 | Family |
| Citation::STYPE_MAR		        | Marriage	       | 20 | Family |
| Citation::STYPE_MARNOTE		    | Marriage Note    | 21 | Family |
| Citation::STYPE_MARNEVER	        | Never Married	   | 22 | Family |
| Citation::STYPE_MARNOKIDS	        | This couple had no children | 23 | Family |
| Citation::STYPE_MAREND			| Marriage ended   | 24 | Family |
| Citation::STYPE_EVENT		        | Individual Event | 30 | [Event](https://github.com/jcobban/Genealogy/wiki/class-Event) |
| Citation::STYPE_MAREVENT	        | Marriage Event   | 31 | Event |
| Citation::STYPE_TODO		        | To-Do            | 40 | [ToDo](https://github.com/jcobban/Genealogy/wiki/class-ToDo) |



### Table of Contents
* [new Citation($parms)](https://github.com/jcobban/Genealogy/wiki/new-Citation)
* [$citation->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Citation::get)
* [$citation->getRecord()](https://github.com/jcobban/Genealogy/wiki/Citation::getRecord)
* [$citation->getPerson()](https://github.com/jcobban/Genealogy/wiki/Citation::getPerson)
* [$citation->getSource()](https://github.com/jcobban/Genealogy/wiki/Citation::getSource)
* [$citation->getDate()](https://github.com/jcobban/Genealogy/wiki/Citation::getDate)
* [$citation->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Citation::set)
* [$citation->setTemplate($template)](https://github.com/jcobban/Genealogy/wiki/Citation::setTemplate)
* [$citation->toHTML()](https://github.com/jcobban/Genealogy/wiki/Citation::toHTML)


Next: [new Citation($parms)](https://github.com/jcobban/Genealogy/wiki/new-Citation)

