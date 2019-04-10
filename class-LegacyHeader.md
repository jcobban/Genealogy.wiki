
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/LegacyHeader.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the LegacyHeader  table (LegacyHeader or tblHR).  There is only once instance of  LegacyHeader which provides access to all of the records in this table.

This table is not used by this application but is maintained for compatibility with Legacy Family Tree.  The contents are:

| item            | setting     |
| --------------- | ----------- |
| Compiler0       | 13 Dec 2009 |
| Compiler1       |  |
| Compiler2       |  |
| Compiler3       |  |
| Compiler4       |  |
| Compiler5       |  |
| Compiler6       |  |
| Compiler7       |  |
| Compiler8       |  |
| Compiler9       |  |
| cReturn0       | 0 |
| cReturn1       | 0 |
| cReturn2       | 0 |
| FileDesc       |  |
| IDIRHead       | 0 |
| IDIRLast       | 0 |
| IDMRHead       | 0 |
| IDMRLast       | 0 |
| IVWhoLast       | 0 |
| Language       | EnglishCA |
| LegacyVer       | 7.4.0.45 |
| MLIDBook       | 0 |
| MLIDLast       | 0 |
| MLWhoLast       | 0 |
| mReturn0       | 0 |
| mReturn1       | 0 |
| mReturn2       | 0 |
| NLIDBook       | 0 |
| NLIDLast       | 30357 |
| NLWhoLast       | 0 |
| NoHolesIR       | -1 |
| NoHolesMR       | -1 |
| SLIDBook       | 0 |
| SLIDLast       | 57014 |
| SLWhoLast       | 0 |
| TagDesc10       |  |
| TagDesc2       |  |
| TagDesc3       |  |
| TagDesc4       |  |
| TagDesc5       |  |
| TagDesc6       |  |
| TagDesc7       |  |
| TagDesc8       |  |
| TagDesc9       |  |
| TempleVer       | 005 |
| UseDelIR       | -1 |
| Version       | 7k  |

## Fields
This record presents the following fields:

| name           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'item'         | string identifier | |
| 'setting'      | string value      | |


### Table of Contents
* [new LegacyHeader()](https://github.com/jcobban/Genealogy/wiki/new-LegacyHeader)
* [$header->get($item)](https://github.com/jcobban/Genealogy/wiki/LegacyHeader::get)
* [foreach($header as $item => $setting)](https://github.com/jcobban/Genealogy/wiki/LegacyHeader::foreach)

Next: [new LegacyHeader()](https://github.com/jcobban/Genealogy/wiki/new-LegacyHeader)
