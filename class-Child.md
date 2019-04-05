# class Child
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Child Relationships table (tblCR or Children).  Each entry in this table contains information about the relationship between a child and the childs's parents.

## Fields
This record presents the following fields:

| name      | description | synonyms |
| --------- | ----------- | -------- |
| 'idcr' | key of record | |
| 'idmr' | IDMR of parents | |
| 'idir' | IDIR of child | |
| 'order' | order in family | 'childorder' |
| 'prefchild'| preferred child | |
| 'idcs' | default status | |
| 'idcpdad' | relation to father | |
| 'idcpmom' | relation to mother | |
| 'cpdadprivate' | rel to dad private? | |
| 'cpmomprivate' | rel to mom private? | |
| 'parsealsd' | deprecated | |
| 'parseald' | deprecated | |
| 'idtrparseal' | deprecated | |
| 'ldsp' | deprecated | |
| 'templetag' | LDS | |
| 'parsealnote' | deprecated | |

## Constants
This class defines the following constants which modify the returned value from `$child->getName()`:

| constant  | description | value |
| --------- | ----------- | ----- |
| Child::NAME_INCLUDE_DATES | include dates in getName | 1;
| Child::NAME_SURNAME_FIRST | surname first in getName | 2;
| Child::NAME_INCLUDE_MDATE | include married date in getName | 4;

### Table of Contents
* [new Child($parms)](https://github.com/jcobban/Genealogy/wiki/new-Child)
* [$Child->getName()](https://github.com/jcobban/Genealogy/wiki/Child-getName)
* [$Child->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Child-get)
* [$Child->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Child-set)
* [$Child->delete($xml)](https://github.com/jcobban/Genealogy/wiki/Child-delete)

Next: [new Child($parms)](https://github.com/jcobban/Genealogy/wiki/new-Child)
