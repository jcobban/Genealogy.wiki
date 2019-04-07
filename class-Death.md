# class Death

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Death  table (Deaths).  Each entry in this table contains the transcription of a Death.

## Fields
This record presents the following fields:

| name           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'd_regdomain'      | Domain               | 'regdomain', 'domain' |
| 'd_regyear'        | registration year    | 'regyear' |
| 'd_regnum'         | registration num     | 'regnum' |
| 'd_regcounty'      | registration county  | 'regcounty','county' |
| 'd_regtownship'    | registration township | 'regtownship','township' |
| 'd_msvol'          | msvol                | 'msvol' |
| 'd_surname'        | surname              | 'surname' |
| 'd_surnamesoundex' | surname soundex      | 'surnamesoundex' |
| 'd_givennames'     | given names          | 'givennames' |
| 'd_sex'            | sex                  | 'sex' |
| 'd_place'          | place                | 'place' |
| 'd_date'           | date                 | 'date' |
| 'd_calcdate'       | calc date            | 'calcdate' |
| 'd_age'            | age                  | 'age' |
| 'd_birthdate'      | birth date           | 'birthdate' |
| 'd_calcbirth'      | calc birth           | 'calcbirth' |
| 'd_occupation'     | occupation           | 'occupation' |
| 'd_marstat'        | marital status       | 'marstat' |
| 'd_birthplace'     | birth place          | 'birthplace' |
| 'd_resplace'       | residence place      | 'resplace' |
| 'd_resont'         | residence in Ontario | 'resont' |
| 'd_rescan'         | residence in Canada  | 'rescan' |
| 'd_cause'          | cause                | 'cause' |
| 'd_duration'       | duration             | 'duration' |
| 'd_phys'           | attendant's          | 'phys','physician','attendant' |
| 'd_physaddr'       | attendant's addr     | 'physaddr' |
| 'd_informant'      | informant            | 'informant' |
| 'd_infrel'         | informant rel        | 'infrel' |
| 'd_infocc'         | informant occ        | 'infocc' |
| 'd_infres'         | informant residence  | 'infres' |
| 'd_religion'       | religion             | 'religion' |
| 'd_fathername'     | father's name        | 'fathername' |
| 'd_fatherbplce'    | father's birth place | 'fatherbplce' |
| 'd_mothername'     | mother's name        | 'mothername' |
| 'd_motherbplce'    | mother's birth place | 'motherbplce' |
| 'd_husbandname'    | husband's name       | 'husbandname' |
| 'd_remarks'        | remarks              | 'remarks' |
| 'd_burplace'       | burial place         | 'burplace' |
| 'd_burdate'        | burial date          | 'burdate' |
| 'd_undertkr'       | undertaker           | 'undertkr' |
| 'd_undertkraddr'   | undertaker addr      | 'undertkraddr' |
| 'd_regdate'        | registration date    | 'regdate' |
| 'd_registrar'      | registrar            | 'registrar' |
| 'd_recordedby'     | recorded by          | 'recordedby' |
| 'd_image'          | image                | 'image' |
| 'd_idir'           | idir                 | 'idir' |
| 'd_originalvolume' | original hard-copy volume | 'originalvolume' |
| 'd_originalpage'   | original page        | 'originalpage' |
| 'd_originalitem'   | original item        | 'originalitem' |
| 'd_changedby'      | changed by           | 'changedby' |


### Table of Contents
* [new Death($parms)](https://github.com/jcobban/Genealogy/wiki/new-Death)
* [$death->getName()](https://github.com/jcobban/Genealogy/wiki/Death::getName)
* [$death->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Death::get)
* [$death->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Death::set)
* [$death->save($xml)](https://github.com/jcobban/Genealogy/wiki/Death::delete)
* [$death->delete($xml)](https://github.com/jcobban/Genealogy/wiki/Death::save)

Next: [new Death($parms)](https://github.com/jcobban/Genealogy/wiki/new-Death)
