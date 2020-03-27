Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Temple.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the LDS Temple table (Temples or tblTR).  Each entry in this table contains the description of a Temple which is referenced by LDS sacraments.

## Fields
This record presents the following fields:

| Temple           | description   | synonyms |
| ---------------- | ------------- | -------- |
| 'idtr'           | unique numeric key.  This is deprecated.|   |
| 'code'           | unique 6 character code       |   |
| 'code2'          | 2 character code for some records       |   |
| 'temple'         | name of the LDS temple       | 'name'  |
| 'templestart'    | start year       |   |
| 'templeend'      | end year       |   |

The records in this table are managed by the [LDS Temples page](https://github.com/jcobban/Genealogy/wiki/FamilyTree-Temples.php).

### Table of Contents
* [new Temple($parms)](https://github.com/jcobban/Genealogy/wiki/new-Temple)
* [$temple->getName()](https://github.com/jcobban/Genealogy/wiki/Temple::getName)
* [$temple->getNotes()](https://github.com/jcobban/Genealogy/wiki/Temple::getNotes)
* [$temple->getZoom()](https://github.com/jcobban/Genealogy/wiki/Temple::getZoom)
* [$temple->getPreposition()](https://github.com/jcobban/Genealogy/wiki/Temple::getPreposition)
* [$temple->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Temple::get)
* [$temple->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Temple::set)

Next: [new Temple($parms)](https://github.com/jcobban/Genealogy/wiki/new-Temple)
