
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/LegacyHeader.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the LegacyHeader  table (LegacyHeader or tblHR).  There is only once instance of  LegacyHeader which provides access to all of the records in this table.

## Fields
This record presents the following fields:

| name           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'item'         | string identifier | |
| 'setting'      | string value      | |


### Table of Contents
* [new LegacyHeader()](https://github.com/jcobban/Genealogy/wiki/new-LegacyHeader)
* [$header->get($item)](https://github.com/jcobban/Genealogy/wiki/LegacyHeader::get)
* [foreach($header as $item => $setting)](https://github.com/jcobban/Genealogy/wiki/LegacyHeader::delete)

Next: [new LegacyHeader()](https://github.com/jcobban/Genealogy/wiki/new-LegacyHeader)
