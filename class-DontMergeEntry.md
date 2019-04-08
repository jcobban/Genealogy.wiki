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


### Table of Contents

* [$dontMergeEntry->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/DontMergeEntry::get)
* [$dontMergeEntry->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/DontMergeEntry::set)
* [$dontMergeEntry->save($xml)](https://github.com/jcobban/Genealogy/wiki/DontMergeEntry::delete)
* [$dontMergeEntry->delete($xml)](https://github.com/jcobban/Genealogy/wiki/DontMergeEntry::save)

Next: [new DontMergeEntry($parms)](https://github.com/jcobban/Genealogy/wiki/new-DontMergeEntry)
