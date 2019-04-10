# class Marriage

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Marriage.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Marriage Transcriptions table (Marriage).  Each entry in this table contains the transcription of a Marriage registration entry, Marriage certficate, Banns certificate, or Marriage LIcense.  Information on the participants of a marriage: the bride, groom, and minister, are recorded in associated records from the [Marriage Participants](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Marriage.inc) table (MarrigeIndi)

## Fields
This record presents the following fields:

| name                  | description       | synonyms |
| --------------------- | ----------------- | -------- |
| 'm_regdomain'         | regdomain         | 'regdomain', 'domain'  |
| 'm_regyear'           | regyear           | 'regyear', 'year'  |
| 'm_regnum'            | regnum            | 'regnum', 'num', 'number'  |
| 'm_msvol'             | msvol             | 'msvol', 'reel'  |
| 'm_regcounty'         | regcounty         | 'regcounty', 'county'  |
| 'm_regtownship'       | regtownship       | 'regtownship', 'township'  |
| 'm_date'              | date              | 'date'  |
| 'm_calcdate'          | calcdate          | 'calcdate'  |
| 'm_place'             | place             | 'place'  |
| 'm_licensetype'       | licensetype       | 'licensetype'  |
| 'm_remarks'           | remarks           | 'remarks'  |
| 'm_changedby'         | changedby         | 'changedby'  |
| 'm_changedate'        | changedate        | 'changedate'  |
| 'm_image'             | image             | 'image'  |
| 'm_registrar'         | registrar         | 'registrar'  |
| 'm_regdate'           | regdate           | 'regdate'  |
| 'm_originalvolume'    | originalvolume    | 'originalvolume'  |
| 'm_originalpage'      | originalpage      | 'originalpage'  |
| 'm_originalitem'      | originalitem      | 'originalitem'  |

### Table of Contents
* [new Marriage($parms)](https://github.com/jcobban/Genealogy/wiki/new-Marriage)
* [$marriage->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Marriage::get)
* [$marriage->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Marriage::set)
* [$marriage->getBride()](https://github.com/jcobban/Genealogy/wiki/getBride::set)
* [$marriage->getGroom()](https://github.com/jcobban/Genealogy/wiki/getGroom::set)
* [$marriage->getMinister()](https://github.com/jcobban/Genealogy/wiki/getMinister::set)
* [$marriage->save($xml)](https://github.com/jcobban/Genealogy/wiki/Marriage::delete)
* [$marriage->delete($xml)](https://github.com/jcobban/Genealogy/wiki/Marriage::save)

Next: [new Marriage($parms)](https://github.com/jcobban/Genealogy/wiki/new-Marriage)
