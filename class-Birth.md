# class Birth
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Birth Transcriptions table (Births).  Each entry in this table contains the transcription of a Birth certificate or registation.

## Fields
This record presents the following fields:

| name           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'b_regdomain'         | domain                | 'regdomain', 'domain' |
| 'b_regyear'           | registration year     | 'regyear', 'year' |
| 'b_regnum'            | registration num      | 'regnum', 'num' |
| 'b_regcounty'         | registration county   | 'regcounty', 'county' |
| 'b_regtownship'       | registration township | 'regtownship', 'township' |
| 'b_msvol'             | Ontario Archives microfilm reel   | 'msvol' |
| 'b_surname'           | surname               | 'surname' |
| 'b_surnamesoundex'    | surname soundex       | 'surnamesoundex' |
| 'b_givennames'        | given names           | 'givennames' |
| 'b_sex'               | sex                   | 'sex' |
| 'b_birthplace'        | birth place           | 'birthplace' |
| 'b_birthdate'         | birth date            | 'birthdate' |
| 'b_calcbirth'         | calc birth            | 'calcbirth' |
| 'b_parentsmarried'    | parents married       | 'parentsmarried' |
| 'b_fathername'        | father's name         | 'fathername' |
| 'b_fatheroccupation'  | father's occupation   | 'fatheroccupation' |
| 'b_fatheroccplace'    | father's occplace     | 'fatheroccplace' |
| 'b_mothername'        | mother's name         | 'mothername' |
| 'b_motheroccupation'  | mother's occupation   | 'motheroccupation' |
| 'b_motheroccplace'    | mother's occplace     | 'motheroccplace' |
| 'b_formerhusband'     | former husband        | 'formerhusband' |
| 'b_marriageplace'     | marriage place        | 'marriageplace' |
| 'b_marriagedate'      | marriage date         | 'marriagedate' |
| 'b_accoucheur'        | accoucheur            | 'accoucheur' |
| 'b_informant'         | informant             | 'informant' |
| 'b_informantres'      | informant res         | 'informantres' |
| 'b_informantrel'      | informant rel         | 'informantrel' |
| 'b_regdate'           | registration date     | 'regdate' |
| 'b_registrar'         | registrar             | 'registrar' |
| 'b_remarks'           | remarks               | 'remarks' |
| 'b_image'             | image                 | 'image' |
| 'b_originalvolume'    | original volume       | 'originalvolume', 'volume' |
| 'b_originalpage'      | original page         | 'originalpage', 'page' |
| 'b_originalitem'      | original item         | 'originalitem', 'item' |
| 'b_idir'              | idir                  | 'idir' |
| 'b_changedby'         | changed by            | 'changedby' |
| 'b_changedate'        | changed date          | 'changedate' |



### Table of Contents
* [new Birth($parms)](https://github.com/jcobban/Genealogy/wiki/new-Birth)
* [$Birth->getName()](https://github.com/jcobban/Genealogy/wiki/Birth-getName)
* [$Birth->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Birth-get)
* [$Birth->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Birth-set)
* [$Birth->delete($xml)](https://github.com/jcobban/Genealogy/wiki/Birth-delete)

Next: [new Birth($parms)](https://github.com/jcobban/Genealogy/wiki/new-Birth)

