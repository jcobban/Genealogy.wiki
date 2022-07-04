# class CensusLine
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/CensusLine.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in a Census Transcriptions tables ([Census1831](https://github.com/jcobban/Genealogy/wiki/class-Census1831), 
[Census1851](https://github.com/jcobban/Genealogy/wiki/class-Census1851),
[Census1861](https://github.com/jcobban/Genealogy/wiki/class-Census1861),
[Census1871](https://github.com/jcobban/Genealogy/wiki/class-Census1871),
[Census1881](https://github.com/jcobban/Genealogy/wiki/class-Census1881),
[Census1891](https://github.com/jcobban/Genealogy/wiki/class-Census1891),
[Census1901](https://github.com/jcobban/Genealogy/wiki/class-Census1901),
[Census1906](https://github.com/jcobban/Genealogy/wiki/class-Census1906),
[Census1911](https://github.com/jcobban/Genealogy/wiki/class-Census1911),
[Census1916](https://github.com/jcobban/Genealogy/wiki/class-Census1916),
[Census1921](https://github.com/jcobban/Genealogy/wiki/class-Census1921)).
Each entry in these tables contains the transcription of a single line from the population schedule of a [Census](https://github.com/jcobban/Genealogy/wiki/class-Census).

## Fields
This exact set of fields depends upon the particular census the following fields are present in most censuses:
|   Field    |   Contents    |
| ---------- | ------------- |
| province   | two character province code |
| district   | district number within the Census. | 
| subdistrict | sub-district identifier with the district |
| division   | enumeration division number within subdistrict |
| page       | page number within enumeration division |
| line       | line within page |
| family     | number used to group members of a household together |
| surname    | surname of the individual |
| surnamesoundex | SOUNDEX code of the surname |
| givennames | given names of the individual |
| sex        | sex of the individual, usually 'M', 'F', or '?' |
| sexclass   | sex of the individual as a CSS class name 'male', 'female', or 'other' |
| age        | age of the individual, usually number of years or number of months if followed by 'm' |
| byear      | birth year, calculated if census only includes age |
| bplace     | birth place |

Each derived class provides access to the static attribute `Censusyyyy::$info` which describes the specific characteristics of each census including the primary key set, the default sort order for [class CensusLineSet](https://github.com/jcobban/Genealogy/wiki/class-CensusLineSet), and the initial row definition of the census.

### Table of Contents
* [new CensusLine($parms, $line)](https://github.com/jcobban/Genealogy/wiki/new-CensusLine)
* [$censusLine->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/CensusLine::get)
* [$censusLine->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/CensusLine::set)

Next: [new CensusLine($parms, $line)](https://github.com/jcobban/Genealogy/wiki/new-CensusLine)
