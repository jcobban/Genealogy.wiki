# function getCountiesJSON(domain)

Up: [Vital Statistics Services](https://github.com/jcobban/Genealogy/wiki/Javascript-Vital-Statistics-Services)

Source: [/jscripts/Ontario.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/Ontario.js)

The function `getCountiesJSON` is called during initialization of a script to initialize a selection list of counties in the specified domain.
The selection list has an `id="RegCounty"` and an associated initialization field which is normally `<input type="hidden" id="RegCountyTxt">`  It has one parameter, the string identifier of an administration [Domain](https://github.com/jcobban/Genealogy/wiki/class-Domain) which is divided into [Counties](https://github.com/jcobban/Genealogy/wiki/class-County) for administration of vital statistics registrations, possibly under a country-specific term.

Note that this function obsoletes the function `getCounties` which obtains information about the counties in the domain as an XML document.

Next: [function gotCountiesJSON(object)](https://github.com/jcobban/Genealogy/wiki/Javascript-gotCountiesJSON)
