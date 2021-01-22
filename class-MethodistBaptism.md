
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/MethodistBaptism.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the MethodistBaptism  table (MethodistBaptisms).  Each entry in this table contains the transcription of a Wesleyan Methodist Baptism.

## Fields
This record presents the following fields:

| name              | description          | synonyms |
| ----------------- | -------------------- | -------- |
| 'idmb'            | unique numeric key   |          |
| 'volume'          | volume               |          |
| 'page'            | page                 |          |
| 'district'        | militia district prior to 1852 or county from 1852 on  |   |
| 'area'            | area or township.  subdivision of district     |   |
| 'givenname'       | given names          |   |
| 'surname'         | surname              |   |
| 'soundslike'      | SOUNDEX code for surname |   |
| 'father'          | father's name        |   |
| 'mother'          | mother's name        |   |
| 'residence'       | residence of parents |   |
| 'birthplace'      | birth place          |   |
| 'birthdate'       | birth date           |   |
| 'baptismdate'     | baptism date         |   |
| 'baptismplace'    | baptism place        |   |
| 'minister'        | minister's name      |   |
| 'idir'            | link to family tree  |   |


### Table of Contents
* [new MethodistBaptism($parms)](https://github.com/jcobban/Genealogy/wiki/new-MethodistBaptism)

Next: [class MethodistBaptismSet](https://github.com/jcobban/Genealogy/wiki/class-MethodistBaptismSet)
