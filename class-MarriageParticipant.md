# class MarriageParticipant

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/MarriageParticipand.inc)

This class is derived from [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Marriage Participants table (MarriageIndi).  Each entry in this table contains the transcription of information about the bride, groom, or officiant from a Marriage registration entry, Marriage certificate, Banns certificate, or Marriage License.  Each of the instances of `class MarriageParticipant` are associated with an instance of [class Marriage](https://github.com/jcobban/Genealogy/wiki/class-Marriage) by shared values of ``m_regdomain``, ``m_regyear``, and ``m_regnum``, and distinguished by the value of ``m_role``.

## Fields
This record presents the following fields:

| name                  | description           | synonyms |
| --------------------- | --------------------- | -------- |
| 'm_regdomain'         | identifier of registration [class Domain](https://github.com/jcobban/Genealogy/Genealogy/wiki/class-Domain)   | 'regdomain', 'domain'  |
| 'm_regyear'           | registration year     | 'regyear', 'year'  |
| 'm_regnum'            | unique number within the domain and registration year | 'regnum', 'num', 'number'  |
| 'm_role'              | single character identifying the role the participant played in the marriage | 'role'  |
| 'm_surname'	    	| surname	    	| 'surname' |
| 'm_surnamesoundex'	| soundex code for surname | 'surnamesoundex' |
| 'm_givennames'	| given names		| 'givennames' |
| 'm_age'		| age		    	| 'age' |
| 'm_byear'	    	| birth year	    	| 'byear' |
| 'm_residence'		| residence		| 'residence' |
| 'm_birthplace'        | birth place		| 'birthplace' |
| 'm_marstat'	    	| marital status	| 'marstat' |
| 'm_occupation'	| occupation		| 'occupation' |
| 'm_fathername'        | father's name		| 'fathername' |
| 'm_mothername'	| mother's name		| 'mothername' |
| 'm_religion'		| religion		| 'religion' |
| 'm_witnessname'	| witness name		| 'witnessname' |
| 'm_witnessres'	| witness residence	| 'witnessres' |
| 'm_remarks'	    	| remarks	    	| 'remarks' |
| 'm_idir'	    	| reference to instance of [`class Person`](https://github.com/jcobban/Genealogy/wiki/class-Person)	    	| 'idir' |


### Table of Contents
* [new MarriageParticipant($parms)](https://github.com/jcobban/Genealogy/wiki/new-MarriageParticipant)
* [$marriageParticipant->set($field, $value)](https://github.com/jcobban/Genealogy/wiki/MarriageParticipant::set) 
* [$marriageParticipant->save()](https://github.com/jcobban/Genealogy/wiki/MarriageParticipant::save)
* [$marriageParticipant->delete()](https://github.com/jcobban/Genealogy/wiki/MarriageParticipant::delete)


Next: [new MarriageParticipant($parms)](https://github.com/jcobban/Genealogy/wiki/new-MarriageParticipant)
