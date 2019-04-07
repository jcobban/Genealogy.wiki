# class Child
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Child Relationships table (tblCR or Children).  Each entry in this table contains information about the relationship between a child and the child's parents.

## Fields
This record presents the following fields:

| name           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'idcr'         | key of record | |
| 'idmr'         | IDMR of parents | |
| 'idir'         | IDIR of child | |
| 'order'        | order in family | 'childorder' |
| 'prefchild'    | preferred child | |
| 'idcs'         | default status | |
| 'idcpdad'      | relation to father | |
| 'idcpmom'      | relation to mother | |
| 'cpdadprivate' | rel to dad private? | |
| 'cpmomprivate' | rel to mom private? | |
| 'parsealsd'    | deprecated    | |
| 'parseald'     | deprecated    | |
| 'idtrparseal'  | deprecated    | |
| 'ldsp'         | deprecated    | |
| 'templetag'    | LDS           | |
| 'parsealnote' | deprecated | |

## Constants
This class defines the following constants which modify the returned value from `$child->getName()`:

| constant                  | description          | value |
| ------------------------- | -------------------- | ----- |
| Child::NAME_INCLUDE_DATES | include dates        | 1     |
| Child::NAME_SURNAME_FIRST | surname first        | 2     |
| Child::NAME_INCLUDE_MDATE | include married date | 4     |

This class defines the following constants which are the valid values of the 'status' field:

| constant                   | description  | value |
| -------------------------- | ------------ | ----- |
| Child::STATUS_NULL	     | null	    | 1     |
| Child::STATUS_NONE	     | none	    | 2     |
| Child::STATUS_STILLBORN    | stillborn    | 3     |
| Child::STATUS_TWIN	     | twin	    | 4     |
| Child::STATUS_ILLEGITIMATE | illegitimate | 5     |

This class defines the following constants which are the valid values of the 'cprel...' fields:

| constant                   | description  | value |
| -------------------------- | ------------ | ----- |
| Child::RELATE_NULL         | null         | 1     |
| Child::RELATE_ADOPTED      | adopted      | 2     |
| Child::RELATE_BIOLOGICAL   | biological   | 3     |
| Child::RELATE_CHALLENGED   | challenged   | 4     |
| Child::RELATE_DISPROVED    | disproved    | 5     |
| Child::RELATE_FOSTER       | foster       | 6     |
| Child::RELATE_GUARDIAN     | guardian     | 7     |
| Child::RELATE_SEALING      | sealing      | 8     |
| Child::RELATE_STEP         | step         | 9     |
| Child::RELATE_UNKNOWN      | unknown      | 10    |
| Child::RELATE_PRIVATE      | private      | 11    |
| Child::RELATE_FAMILYMEMBER | familymember | 12    |
| Child::RELATE_ILLEGITIMATE | illegitimate | 13    |


### Table of Contents
* [new Child($parms)](https://github.com/jcobban/Genealogy/wiki/new-Child)
* [$child->getName()](https://github.com/jcobban/Genealogy/wiki/Child::getName)
* [$child->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Child::get)
* [$child->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Child::set)
* [$child->save($xml)](https://github.com/jcobban/Genealogy/wiki/Child::save)
* [$child->delete($xml)](https://github.com/jcobban/Genealogy/wiki/Child::delete)

Next: [new Child($parms)](https://github.com/jcobban/Genealogy/wiki/new-Child)
