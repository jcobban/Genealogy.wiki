# class CensusLine
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in a Census Transcriptions table (Census1831, 
Census1851, Census1861,	 Census1871, Census1881,	Census1891,	Census1901,	Census1906,	Census1911,	Census1916, or	Census1921).
Each entry in this table contains the transcription of a single line from the population schedule of a [Census](https://github.com/jcobban/Genealogy/wiki/class-Census).

## Fields
This exact set of fields depends upon the particular census the following fields are present in most censuses:
* 'province'
* 'district'	
* 'subdistrict'	
* 'division'	
* 'page'	
* 'line'	
* 'family'	
* 'surname'	
* 'surnamesoundex'	
* 'givennames'		
* 'sex'		
* 'age'		
* 'byear'
* 'bplace'

This class is extended by classes `Census1851`, `Census1861`, `Census1871`, `Census1881`, `Census1891`, `Census1901`, `Census1906`, `Census1911`, `Census1916`, and `Census1921` for the sole purpose of providing access to the static attribute `Censusyyyy::$info` which describes the specific characteristics of each census including the primary key set, the default sort order for [class CensusLineSet](https://github.com/jcobban/Genealogy/wiki/class-CensusLineSet), and the initial row definition of the census.

### Table of Contents
* [new CensusLine($parms, $line)](https://github.com/jcobban/Genealogy/wiki/new-CensusLine)
* [$censusLine->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/CensusLine::get)
* [$censusLine->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/CensusLine::set)

Next: [new CensusLine($parms, $line)](https://github.com/jcobban/Genealogy/wiki/new-CensusLine)
