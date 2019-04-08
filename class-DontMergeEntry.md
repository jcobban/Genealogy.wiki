# class DontMergeEntry

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/DontMergeEntry.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the DontMergeEntry  table (DontMergeEntries or tblDM).  Each entry in this table contains the description of a pair of Persons who should never be merged even though they look very similar.

## Fields
This record presents the following fields:

| name           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'idirleft'         | idirleft | |
| 'idirright'         | idirright | |

This is managed by the [Do Not Merge Individuals List Dialog](https://www.jamescobban.net/FamilyTree/DontMergeEntries.php?lang=en).


Next: [class DontMergeEntrySet](https://github.com/jcobban/Genealogy/wiki/class-DontMergeEntrySet)
