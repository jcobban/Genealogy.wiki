Up: [Census Implementation](https://github.com/jcobban/Genealogy/wiki/Census-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/database/EditCensuses.js)

This script implements the dynamic functionality of the page 
[CensusForm.php](https://github.com/jcobban/Genealogy/wiki/Census-EditCensuses.php) which is a script for administering information recorded about each supported census enumeration.
When adding a new [class Census](https://github.com/jcobban/Genealogy/wiki/class-Census) this script requests information from the server about how it will initialize the new instance so that the displayed defaults are the same as the defaults that the class will assign.  It also searches the table of instances of [class Source](https://github.com/jcobban/Genealogy/wiki/class-Source) to look for an existing match.


Next: [CensusForm.php](https://github.com/jcobban/Genealogy/wiki/Census-EditCensuses.php)


