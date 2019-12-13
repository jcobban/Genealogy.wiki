# class MarriageParticipant

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/MarriageParticipand.inc)

This class is derived from [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Marriage Participants table (MarriageIndi).  Each entry in this table contains the transcription of information about the bride, groom, or officiant from a Marriage registration entry, Marriage certificate, Banns certificate, or Marriage License.  Each of the instances of `class MarriageParticipant` are associated with an instance of [class Marriage](https://github.com/jcobban/Genealogy/wiki/class-Marriage) by shared values of ``m_regdomain``, ``m_regyear``, and ``m_regnum``, and distinguished by the value of ``m_role``.

## Fields
This record presents the following fields:

| name                  | description           | synonyms |
| --------------------- | --------------------- | -------- |
| 'regdomain'         | identifier of registration [class Domain](https://github.com/jcobban/Genealogy/Genealogy/wiki/class-Domain)   | 'domain'  |
| 'regyear'           | registration year     | 'year'  |
| 'regnum'            | unique number within the domain and registration year | 'num', 'number'  |
| 'role'              | single character identifying the role the participant played in the marriage |   |
| 'surname'	    	| surname	    	|  |
| 'surnamesoundex'	| soundex code for surname |  |
| 'givennames'	| given names		|  |
| 'age'		| age		    	|  |
| 'byear'	    	| birth year	    	| ' |
| 'residence'		| residence		|  |
| 'birthplace'        | birth place		|  |
| 'marstat'	    	| marital status	|  |
| 'occupation'	| occupation		|  |
| 'fathername'        | father's name		|  |
| 'mothername'	| mother's name		|  |
| 'religion'		| religion		|  |
| 'witnessname'	| witness name		|  |
| 'witnessres'	| witness residence	|  |
| 'remarks'	    	| remarks	    	|  |
| 'idir'	    	| reference to instance of [`class Person`](https://github.com/jcobban/Genealogy/wiki/class-Person)	    	|  |




### Table of Contents
* [new MarriageParticipant($parms)](https://github.com/jcobban/Genealogy/wiki/new-MarriageParticipant)
* [$marriageParticipant->set($field, $value)](https://github.com/jcobban/Genealogy/wiki/MarriageParticipant::set) 
* [$marriageParticipant->save()](https://github.com/jcobban/Genealogy/wiki/MarriageParticipant::save)
* [$marriageParticipant->delete()](https://github.com/jcobban/Genealogy/wiki/MarriageParticipant::delete)


Next: [new MarriageParticipant($parms)](https://github.com/jcobban/Genealogy/wiki/new-MarriageParticipant)
