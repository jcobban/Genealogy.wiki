# $lineset->getStatistics()

Up: [class CensusLineSet](https://github.com/jcobban/Genealogy/wiki/class-CensusLineSet)

This method returns statistics of the progress of the transcription on a page by page basis. 

It returns an array of statistics where each row of the array is an associative array containing the following fields.

| field     | description |
| --------- | ----------- |
| 'page'           | page number                        |
| 'namecount'	   | number of lines with given name    |
| 'agecount'	   | number of lines with age		|
| 'idircount'	   | number of lines with IDIR		|
| 'pt_population'  | number of non-blank lines in original |
| 'pt_transcriber' | name of transcriber		|
| 'pt_proofreader' | name of proofreader		|

This array contains a row for every page within the selection, including rows for which 'namecount', 'agecount', and 'idircount' are all zero because no records are transcribed for that page.

Next: [class CensusSet](https://github.com/jcobban/Genealogy/wiki/class-CensusSet)
