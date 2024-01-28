# function getCountiesJSON(domain)

Up: [Vital Statistics Services](https://github.com/jcobban/Genealogy/wiki/Javascript-Vital-Statistics-Services)

Source: [/jscripts/Ontario.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/Ontario.js)

The function `getCountiesJSON` is called during initialization of a script to initialize a selection list of counties in the specified domain.
The selection list has an `id="RegCounty"` and an associated initialization field which is normally `<input type="hidden" id="RegCountyTxt">`  It has one parameter, the string identifier of an administration [Domain](https://github.com/jcobban/Genealogy/wiki/class-Domain) which is divided into [Counties](https://github.com/jcobban/Genealogy/wiki/class-County) for administration of vital statistics registrations, possibly under a country-specific term.

Parameters:
												
| name       | contents         |
| ---------- | ---------------- |
| domain     | string identifying an instance of Domain, for example 'CAON'.	|

Note that this function obsoletes the function `getCounties` which obtains information about the counties in the domain as an XML document.

![Image of Typical Prompt for Registration County and Township](https://www.jamescobban.net/Images/RegistrationCountyTownship.png)

This is typically represented by HTML which looks like the following:

```html
        <div class="row" id="CountyTownshipRow">
          <div class="column1">
            <label class="labelCol1" for="RegCounty">
                Regist'n: County:
            </label>
          <select name="RegCounty" id="RegCounty" size="1"
                    class="black white left">
          </select>
        </div>
          <div class="column2">
            <label class="labelCol2" for="RegTownship">
                Township:
            </label>
            <input name="RegTownship" id="RegTownship"
                    type="text" size="20" maxlength="40" 
                    value="$REGTOWNSHIP" 
                    class="black white left">
        </div>
```

Next: [function gotCountiesJSON(object)](https://github.com/jcobban/Genealogy/wiki/Javascript-gotCountiesJSON)
