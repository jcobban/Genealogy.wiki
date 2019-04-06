# class CountyMarriageReport

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the CountyMarriageReport  table (CountyMarriageReports).  Each entry in this table contains the description of a County Marriage Report as submitted annually by an officiant to the Ontario Registrar prior to 1867.

## Fields
This record presents the following fields:
| name           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'm_regdomain'      | [Domain](https://github.com/jcobban/Genealogy/wiki/class-Domain)) identifier | 'regdomain', 'domain' |
| 'm_volume'         | Ontario Archives microfilm volume | 'volume' |
| 'm_reportno'       | report no       | 'reportno' |
| 'm_page'           | page           | 'page' |
| 'm_givennames'     | give nnames     | 'givennames' |
| 'm_surname'        | surname        | 'surname' |
| 'm_surnamesoundex' | surname soundex | 'surnamesoundex' |
| 'm_faith'          | faith          | 'faith' |
| 'm_residence'      | residence      | 'residence' |
| 'm_image'          | image          | 'image' |
| 'm_idir'           | link to family tree | 'idir' |
| 'm_remarks'        | remarks        | 'remarks' |


### Table of Contents
* [new CountyMarriageReport($parms)](https://github.com/jcobban/Genealogy/wiki/new-CountyMarriageReport)
* [$report->getName()](https://github.com/jcobban/Genealogy/wiki/CountyMarriageReport-:wgetName)
* [$report->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/CountyMarriageReport-get)
* [$report->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/CountyMarriageReport-set)
* [$report->save($xml)](https://github.com/jcobban/Genealogy/wiki/CountyMarriageReport-delete)
* [$report->delete($xml)](https://github.com/jcobban/Genealogy/wiki/CountyMarriageReport-save)

Next: [new CountyMarriageReport($parms)](https://github.com/jcobban/Genealogy/wiki/new-CountyMarriageReport)
