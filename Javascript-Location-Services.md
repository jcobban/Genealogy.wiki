Up: [JavaScript Programming Guide](https://github.com/jcobban/Genealogy/wiki/Javascript-Programming-Guide)

Javascript Location services implements dynamic functionality for text input fields which represent instances of `class Location` or `class Temple`.

These methods are implemented in [locationCommon.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/locationCommon.js) and [templeCommon.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/templeCommon.js).  These methods depend upon dialog templates that are defined in [locationDialogs.html](https://github.com/jcobban/Genealogy/blob/master/templates/locationDialogs.html) and [templeDialogs.html](https://github.com/jcobban/Genealogy/blob/master/templates/templeDialogs.html).  The [class FtTemplate](https://github.com/jcobban/Genealogy/wiki/class-FtTemplate) ensures that these dialogs are included in the generated page if either locationCommon.js or templeCommon.js is used by an application template.

### Table of Contents

* [exports](https://github.com/jcobban/Genealogy/wiki/locationCommon_exports)
* [table evtLocAbbrs](https://github.com/jcobban/Genealogy/wiki/evtLocAbbrs)
* [function locationChanged(event)](https://github.com/jcobban/Genealogy/wiki/Javascript-locationChanged)
* [function gotLocationJSON(response)](https://github.com/jcobban/Genealogy/wiki/Javascript-gotLocationJSON)
* [function locationChosen(event)](https://github.com/jcobban/Genealogy/wiki/Javascript-locationChosen)
* [function templeChanged(event)](https://github.com/jcobban/Genealogy/wiki/Javascript-templeChanged)
* [function gotTempleJSON(response)](https://github.com/jcobban/Genealogy/wiki/Javascript-gotTempleJSON)
* [function templeChosen(event)](https://github.com/jcobban/Genealogy/wiki/Javascript-templeChosen)

Next: [function locationChanged(event)](https://github.com/jcobban/Genealogy/wiki/Javascript-locationChanged)