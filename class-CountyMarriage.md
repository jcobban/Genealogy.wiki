# class CountyMarriage

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the CountyMarriage  table (CountyMarriages).  Each entry in this table contains the description of a Marriage as reported by an officiant to the County Registrar prior to 1867.

## Fields
This record presents the following fields:

| name           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'm_regdomain'      | [Domain](https://github.com/jcobban/Genealogy/wiki/class-Domain)) identifier | 'regdomain', 'domain', 'm_domain'  |
| 'm_volume'            | volume        | 'volume'   |
| 'm_reportno'          | reportno      | 'reportno'   |
| 'm_itemno'            | itemno        | 'itemno'   |
| 'm_role'              | role          | 'role'   |
| 'm_givennames'        | givennames    | 'givennames'   |
| 'm_surname'           | surname       | 'surname'   |
| 'm_surnamesoundex'    | surnamesoundex | 'surnamesoundex'   |
| 'm_age'               | age           | 'age'   |
| 'm_residence'         | residence     | 'residence'   |
| 'm_birthplace'        | birthplace    | 'birthplace'   |
| 'm_fathername'        | fathername    | 'fathername'   |
| 'm_mothername'        | mothername    | 'mothername'   |
| 'm_date'              | date          | 'date'   |
| 'm_licensetype'       | licensetype   | 'licensetype'   |
| 'm_witnessname'       | witnessname   | 'witnessname'   |
| 'm_idir'              | idir          | 'idir'   |
| 'm_remarks'           | remarks       | 'remarks'   |


### Table of Contents
* [new CountyMarriage($parms)](https://github.com/jcobban/Genealogy/wiki/new-CountyMarriage)
* [$countyMarriage->getName()](https://github.com/jcobban/Genealogy/wiki/CountyMarriage-getName)
* [$countyMarriage->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/CountyMarriage-get)
* [$countyMarriage->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/CountyMarriage-set)
* [$countyMarriage->save($xml)](https://github.com/jcobban/Genealogy/wiki/CountyMarriage-delete)
* [$countyMarriage->delete($xml)](https://github.com/jcobban/Genealogy/wiki/CountyMarriage-save)

Next: [new CountyMarriage($parms)](https://github.com/jcobban/Genealogy/wiki/new-CountyMarriage)
