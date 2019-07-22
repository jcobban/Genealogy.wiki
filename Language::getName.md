# $language->getName()

Up: [class Language](https://github.com/jcobban/Genealogy/wiki/class-Language)

This returns the English version of the name of the Language. 

It overloads the base implementation as follows: if the constructor was invoked with a country-qualified language code, where the supplied country code is defined, then this returns the name of the language qualified by the name of the country, for example "English(Canada)".


Next: [$language->getNativeName()](https://github.com/jcobban/Genealogy/wiki/Language::getNativeName)
