Up: [Census Implementation](https://github.com/jcobban/Genealogy/wiki/Census-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/database/CensusGetDistrictsJSON.php)

This script returns a JSON document describing the census districts defined for a particular census and province.

Parameters (passed by method=get):

| Name          | Description   |
| ------------- | ------------- |
| Census        | 2 character country code plus 4 digit year      |
| Province      | 2 letter province code within Canada if only the districts within a specific province are requested. |
| State         | 2 letter state code within the USA if only districts within a specific state are requested.  |
| Lang		| preferred language of communication	|

An example listing the districts within New Brunswick for the 1891 census.
```json

```				

Next: [CensusForm.js](https://github.com/jcobban/Genealogy/wiki/Census-CensusForm.js)

