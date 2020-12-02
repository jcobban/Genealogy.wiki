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
{
"get" : {"Census": "CA1891", "Province": "NB"},
"11" : "Albert (NB)",
"12" : "Carleton (NB)",
"13" : "Charlotte (NB)",
"14" : "Gloucester (NB)",
"15" : "Kent (NB)",
"16" : "King's (NB)",
"17" : "Northumberland (NB)",
"18" : "Queen's (NB)",
"19" : "Restigouche (NB)",
"21" : "Saint John (NB)",
"20" : "Saint John City (NB)",
"22" : "Sunbury (NB)",
"23" : "Victoria (NB)",
"24" : "Westmorland (NB)",
"25" : "York (NB)"
}
```				

Next: [CensusGetSubDistL.php](https://github.com/jcobban/Genealogy/wiki/Census-CensusGetSubDistL.php)
