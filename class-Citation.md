# class Citation
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Citation table (Citations).  Each entry in this table contains a citation to a [Source](https://github.com/jcobban/Genealogy/wiki/class-Source).

## Fields
This record presents the following fields:

| field name             | description             | synonyms |
| ---------------------- | ----------------------- | --------- |
| 'idsx'                 | idsx                    | |
| 'idsr'                 | idsr                    | |
| 'idime'                | idime                   | 'idir', 'idmr', 'ider', 'idcr', 'idnx'|
| 'type'                 | type                    | |
| 'srcdetail'            | detail                  | 'detail' |
| 'srcprintdetail'       | print detail            | 'printdetail' |
| 'srcdettext'           | det text                | 'dettext' |
| 'srcprinttext'         | print text              | 'printtext' |
| 'srcdetnote'           | det note                | 'detnote' |
| 'srcprintnote'         | print note              | 'printnote' |
| 'srcprint'             | print                   | 'print' |
| 'srcsurety'            | surety                  | 'surety' |
| 'enteredsd'            | enteredsd               | |
| 'enteredd'             | enteredd                | |
| 'filingref'            | filingref               | |
| 'order'                | order                   | |
| 'used'                 | used                    | |
| 'verified'             | verified                | |
| 'content'              | content                 | |
| 'override'             | override                | |
| 'overridefootnote'     | override footnote       | |
| 'overridesubsequent'   | override subsequent     | |
| 'overridebibliography' | override bibliography   | |


## Constants
This class defines the following constants which indicate the type of fact or event that the Citation
documents:

| constant  | description | value |
| --------- | ----------- | ----- |
| Citation::STYPE_UNSPECIFIED		| unspecified      | 0 |
| Citation::STYPE_NAME				| name             | 1 |
| Citation::STYPE_BIRTH				| birth            | 2 |
| Citation::STYPE_CHRISTEN			| christen         | 3 |
| Citation::STYPE_DEATH				| death            | 4 |
| Citation::STYPE_BURIED			| buried           | 5 |
| Citation::STYPE_NOTESGENERAL		| general notes    | 6 |
| Citation::STYPE_NOTESRESEARCH		| research notes   | 7 |
| Citation::STYPE_NOTESMEDICAL		| medical notes    | 8 |
| Citation::STYPE_DEATHCAUSE		| deathcause       | 9 |
| Citation::STYPE_LDSB				| Baptism          | 15 |
| Citation::STYPE_LDSE				| Endowment        | 16 |
| Citation::STYPE_LDSC				| Confirmation     | 26 |
| Citation::STYPE_LDSI				| Initiatory       | 27 |
| Citation::STYPE_ALTNAME			| alternate name   | 10 |
| Citation::STYPE_CHILDSTATUS	    | Child Status     | 11 |
| Citation::STYPE_CPRELDAD	        | Relationship to Father | 12 |
| Citation::STYPE_CPRELMOM	        | Relationship to Mother | 13 |
| Citation::STYPE_LDSP		        | Sealed to Parents | 17 |
| Citation::STYPE_LDSS		        | Sealed to Spouse | 18 |
| Citation::STYPE_NEVERMARRIED	    | This individual never married  | 19 |
| Citation::STYPE_MAR		        | Marriage	       | 20 |
| Citation::STYPE_MARNOTE		    | Marriage Note    | 21 |
| Citation::STYPE_MARNEVER	        | Never Married	   | 22 |
| Citation::STYPE_MARNOKIDS	        | This couple had no children | 23 |
| Citation::STYPE_MAREND			| Marriage ended   | 24 |		// 
| Citation::STYPE_EVENT		        | Individual Event | 30 |
| Citation::STYPE_MAREVENT	        | Marriage Event   | 31 |
| Citation::STYPE_TODO		        | To-Do            | 40 |


### Table of Contents
* [new Citation($parms)](https://github.com/jcobban/Genealogy/wiki/new-Citation)
* [$Citation->getName()](https://github.com/jcobban/Genealogy/wiki/Citation::getName)
* [$Citation->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Citation::get)
* [$Citation->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Citation::set)
* [$Citation->save($xml)](https://github.com/jcobban/Genealogy/wiki/Citation::delete)
* [$Citation->delete($xml)](https://github.com/jcobban/Genealogy/wiki/Citation::save)

Next: [new Citation($parms)](https://github.com/jcobban/Genealogy/wiki/new-Citation)

