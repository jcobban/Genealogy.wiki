# class Marriage

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Marriage.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Marriage Transcriptions table (Marriage).  Each entry in this table contains the transcription of a Marriage registration entry, Marriage certficate, Banns certificate, or Marriage LIcense.  Information on the participants of a marriage: the bride, groom, and minister, are recorded in associated records from [class MarriageParticipant](https://github.com/jcobban/Genealogy/Genealogy/wiki/class-MarriageParticipant) table (MarrigeIndi)

## Fields
This record presents the following fields:

| name                  | description                 | synonyms |
| --------------------- | --------------------------- | -------- |
| 'm_regdomain'         | identifier of registration [class Domain](https://github.com/jcobban/Genealogy/Genealogy/wiki/class-Domain)               | 'regdomain', 'domain'  |
| 'm_regyear'           | registration year           | 'regyear', 'year'  |
| 'm_regnum'            | unique number identifying registration within registration year and domain            | 'regnum', 'num', 'number'  |
| 'm_msvol'             | Microfilm reel number       | 'msvol', 'reel'  |
| 'm_regcounty'         | registration county         | 'regcounty', 'county'  |
| 'm_regtownship'       | registration township       | 'regtownship', 'township'  |
| 'm_date'              | marriage date               | 'date'  |
| 'm_calcdate'          | numeric date for sorting    | 'calcdate'  |
| 'm_place'             | marriage place              | 'place'  |
| 'm_licensetype'       | license, banns, or other document type code       | 'licensetype'  |
| 'm_remarks'           | remarks                     | 'remarks'  |
| 'm_changedby'         | changed by                  | 'changedby'  |
| 'm_changedate'        | changed date                | 'changedate'  |
| 'm_image'             | URL of image of original document | 'image'  |
| 'm_registrar'         | registrar         | 'registrar'  |
| 'm_regdate'           | regdate           | 'regdate'  |
| 'm_originalvolume'    | originalvolume    | 'originalvolume'  |
| 'm_originalpage'      | originalpage      | 'originalpage'  |
| 'm_originalitem'      | originalitem      | 'originalitem'  |

### Table of Contents
* [new Marriage($parms)](https://github.com/jcobban/Genealogy/wiki/new-Marriage)
* [$marriage->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Marriage::set)
* [$marriage->getBride()](https://github.com/jcobban/Genealogy/wiki/Marriage::getBride)
* [$marriage->getGroom()](https://github.com/jcobban/Genealogy/wiki/Marriage::getGroom)
* [$marriage->getMinister()](https://github.com/jcobban/Genealogy/wiki/Marriage::getMinister)

Next: [new Marriage($parms)](https://github.com/jcobban/Genealogy/wiki/new-Marriage)
