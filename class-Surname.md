
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Surname.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Surname table (`Surnames` or `tblNR`).  Each entry in this table contains the description of a family name or surname.

## Fields
This record presents the following fields:

| Surname           | description                      | synonyms |
| ----------------- | -------------------------------- | -------- |
| 'idnr'            | unique numeric key.  This is no longer used because it would permit multiple records with the same surname value to be created. |   |
| 'surname'         | surname, unique key              |   |
| 'soundslike'      | SOUNDEX code used if client specifically requests a search by SOUNDEX |   |
| 'pattern'         | regular expression pattern used for default search.  If this is empty the default search is for exact match ignoring case.      |   |
| 'notes'           | Rich text notes about the surname.                 |   |

The records in this table are managed by the [Surname Page](https://www.jamescobban.net/FamilyTree/Names.php).

### Table of Contents

* [new Surname($parms)](https://github.com/jcobban/Genealogy/wiki/new-Surname)
* [$surname->getName()](https://github.com/jcobban/Genealogy/wiki/Surname::getName)
* [$surname->getSurname()](https://github.com/jcobban/Genealogy/wiki/Surname::getSurname)
* [$surname->getCount()](https://github.com/jcobban/Genealogy/wiki/Surname::getCount)
* [$surname->next()](https://github.com/jcobban/Genealogy/wiki/Surname::next)
* [$surname->save($xml)](https://github.com/jcobban/Genealogy/wiki/Surname::save)
* [Surname::getInitials($options)](https://github.com/jcobban/Genealogy/wiki/Surname::getInitials)


Next: [new Surname($parms)](https://github.com/jcobban/Genealogy/wiki/new-Surname)
