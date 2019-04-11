
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/MethodistBaptism.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the MethodistBaptism  table (MethodistBaptisms).  Each entry in this table contains the transcription of a Methodist Baptism.

## Fields
This record presents the following fields:

| name              | description   | synonyms |
| ----------------- | ------------- | -------- |
| 'idmb'            | idmb          |   |
| 'volume'          | volume        |   |
| 'page'            | page          |   |
| 'district'        | district      |   |
| 'area'            | area          |   |
| 'givenname'       | givenname     |   |
| 'surname'         | surname       |   |
| 'father'          | father        |   |
| 'mother'          | mother        |   |
| 'residence'       | residence     |   |
| 'birthplace'      | birth place    |   |
| 'birthdate'       | birth date     |   |
| 'baptismdate'     | baptism date   |   |
| 'baptismplace'    | baptism place  |   |
| 'minister'        | minister      |   |
| 'idir'            | idir          |   |



## Constants
This class defines the following constants which indicate the purpose to which the record is put:

| constant                  | description          | value |
| ------------------------- | -------------------- | ----- |

### Table of Contents
* [new MethodistBaptism($parms)](https://github.com/jcobban/Genealogy/wiki/new-MethodistBaptism)
* [$baptism->getName()](https://github.com/jcobban/Genealogy/wiki/MethodistBaptism::getName)
* [$baptism->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/MethodistBaptism::get)
* [$baptism->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/MethodistBaptism::set)
* [$baptism->save($xml)](https://github.com/jcobban/Genealogy/wiki/MethodistBaptism::delete)
* [$baptism->delete($xml)](https://github.com/jcobban/Genealogy/wiki/MethodistBaptism::save)

Next: [new MethodistBaptism($parms)](https://github.com/jcobban/Genealogy/wiki/new-MethodistBaptism)
