
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/DontMergeEntry.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the DontMergeEntry  table (DontMergeEntries or tblDM).  Each entry in this table contains the description of a pair of Persons who should never be merged even though they look very similar.

## Fields
This record presents the following fields:

| name               | description   | synonyms |
| ------------------ | ------------- | -------- |
| 'idirleft'         | first idir    | |
| 'idirright'        | second idir   | |
| 'left.givenname    | given name of first person | lgivenname |
| 'left.surname      | surname of first person    | lsurname   |
| 'left.birthdate    | birth date of first person | lbirthdate |
| 'left.deathdate    | death date of first person | ldeathdate |
| 'left.fieldname    | any fieldname of first person  | lfieldname |
| 'right.givenname   | given name of second person | rgivenname |
| 'right.surname     | surname of second person    | rsurname   |
| 'right.birthdate   | birth date of second person | rbirthdate |
| 'right.deathdate   | death date of second person | rdeathdate |
| 'right.fieldname   | any fieldname of second person  | rfieldname |

This is viewed by the [Do Not Merge Individuals List Dialog](https://www.jamescobban.net/FamilyTree/DontMergeEntries.php?lang=en).

### Table of Contents
* [new DontMergeEntry($parms)](https://github.com/jcobban/Genealogy/wiki/new-DontMergeEntry)
* [$address->getPersonLeft()](https://github.com/jcobban/Genealogy/wiki/DontMergeEntry::getPersonLeft)
* [$address->getPersonRight()](https://github.com/jcobban/Genealogy/wiki/DontMergeEntry::getPersonRight)
* [$address->offsetExists($fieldname)](https://github.com/jcobban/Genealogy/wiki/DontMergeEntry::offsetExists)


Next: [new DontMergeEntry($parms)](https://github.com/jcobban/Genealogy/wiki/new-DontMergeEntry)
