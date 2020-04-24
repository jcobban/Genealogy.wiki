Up: [Census Implementation](https://github.com/jcobban/Genealogy/wiki/Census-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/database/ReqUpdatePages.php)

This script displays a page for requesting the page for administering information maintained about all of the pages in a particular enumeration division.

Parameters (passed by method=get):

| Name          | Description   |
| ------------- | ------------- |
| Census        | the identifier of a particular instance of [class Census](https://github.com/jcobban/Genealogy/wiki/class-Census).  A 2 character ISO country code plus 4 digit year      |
| Province      | 2 letter province code (CE, CW, NS, NB, or PI) for pre-confederation census	|
| District      | district (County or Electoral District) number		|
| SubDistrict	| subdistrict (Township) identifier within district	|
| Division	| optional division number within subdistrict		|
| lang		| requested language of communication with the user	|

						

Next: [ReqUpdateSubDists.js](https://github.com/jcobban/Genealogy/wiki/Census-ReqUpdateSubDists.js)

