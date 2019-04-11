# class Name

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Name.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Name  table (Names or tblNX).  Each entry in this table contains the description of a Name by which a [Person](https://github.com/jcobban/Genealogy/wiki/class-Person) was known.

## Fields
This record presents the following fields:

| name                  | description           | synonyms |
| --------------------- | --------------------- | -------- |
| 'idnx'                | idnx                  |   |
| 'idnr'                | idnr                  |   |
| 'idir'                | idir                  |   |
| 'surname'             | surname               |   |
| 'soundslike'          | soundslike            |   |
| 'givenname'           | givenname             |   |
| 'prefix'              | prefix                |   |
| 'title'               | title                 |   |
| 'userref'             | userref               |   |
| 'order'               | order                 |   |
| 'marriednamecreatedby'| married name created by | 'createdby'  |
| 'birthsd'             | birthsd               |   |
| 'preferredaka'        | preferredaka          |   |
| 'akanote'             | aka note              | 'namenote', 'notes'  |
| 'idmr'                | idmr                  | 'mariednamemaridid'  |
| 'treename'            | treename              |   |

## Constants
This class defines the following constants which indicate the purpose to which the record is put:

| constant                  | description          | value |
| ------------------------- | -------------------- | ----- |
| Name::PRIMARY             | primary name         | 0 |
| Name::MARRIED             | married name         | -1 |
| Name::NAME_INCLUDE_DATES  | name_include_dates   | 1 |
| Name::NAME_SURNAME_FIRST  | name_surname_first   | 2 |
| Name::NAME_INCLUDE_LOCS   | name_include_locs    | 4 |


### Table of Contents
* [new Name($parms)](https://github.com/jcobban/Genealogy/wiki/new-Name)
* [$name->getName()](https://github.com/jcobban/Genealogy/wiki/Name::getName)
* [$name->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Name::get)
* [$name->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Name::set)
* [$name->save($xml)](https://github.com/jcobban/Genealogy/wiki/Name::delete)
* [$name->delete($xml)](https://github.com/jcobban/Genealogy/wiki/Name::save)

