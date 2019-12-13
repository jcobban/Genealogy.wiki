# class Marriage

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Marriage.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Marriage Transcriptions table (Marriage).  Each entry in this table contains the transcription of a Marriage registration entry, Marriage certficate, Banns certificate, or Marriage LIcense.  Information on the participants of a marriage: the bride, groom, and minister, are recorded in associated records from [class MarriageParticipant](https://github.com/jcobban/Genealogy/wiki/class-MarriageParticipant) table (MarrigeIndi)

## Fields
This record presents the following fields:

| name                  | description                 | synonyms |
| --------------------- | --------------------------- | -------- |
| 'regdomain'         | identifier of registration [class Domain](https://github.com/jcobban/Genealogy/wiki/class-Domain)               | 'domain'  |
| 'regyear'           | registration year           | 'year'  |
| 'regnum'            | unique number identifying registration within registration year and domain            | 'num', 'number'  |
| 'msvol'             | Microfilm reel number       | 'reel'  |
| 'regcounty'         | registration county         | 'county'  |
| 'regtownship'       | registration township       | 'township'  |
| 'date'              | marriage date               |  |
| 'calcdate'          | numeric date for sorting    |   |
| 'place'             | marriage place              |   |
| 'licensetype'       | license, banns, or other document type code       |  |
| 'remarks'           | remarks                     |   |
| 'changedby'         | changed by                  |   |
| 'changedate'        | changed date                |   |
| 'image'             | URL of image of original document | |
| 'registrar'         | registrar         |   |
| 'regdate'           | regdate           |   |
| 'originalvolume'    | originalvolume    |   |
| 'originalpage'      | originalpage      |   |
| 'originalitem'      | originalitem      |   |


### Table of Contents
* [new Marriage($parms)](https://github.com/jcobban/Genealogy/wiki/new-Marriage)
* [$marriage->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Marriage::set)
* [$marriage->getBride()](https://github.com/jcobban/Genealogy/wiki/Marriage::getBride)
* [$marriage->getGroom()](https://github.com/jcobban/Genealogy/wiki/Marriage::getGroom)
* [$marriage->getMinister()](https://github.com/jcobban/Genealogy/wiki/Marriage::getMinister)

Next: [new Marriage($parms)](https://github.com/jcobban/Genealogy/wiki/new-Marriage)
