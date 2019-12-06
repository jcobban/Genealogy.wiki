Up: [Top Level Implementation](https://github.com/jcobban/Genealogy/wiki/Top-Level-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/genCountry.php)

This script displays the page summarizing services that are provided for a particular country. You get to this script for a particular country from [CountriesEdit.php](https://github.com/jcobban/Genealogy/wiki/TopLevel-CountriesEdit.php).

When invoked by `method='get'` it supports the following parameters:

| parameter      | description  |
| -------------- | ------------ |
| 'cc'           | the [ISO 3166-1](https://en.wikipedia.org/wiki/ISO_3166-1) 2-character code for the country      |
| 'lang'         | the language selection as an [IETF BCP 47](https://en.wikipedia.org/wiki/IETF_language_tag) code       |

This script displays a dialog such as:

![Country page for USA](https://www.jamescobban.net/Images/CountryPageUSA2.png)

The page includes a combination of static and dynamic information.  The static information is obtained from a template file `genCountry$cc$lang.html` where `$cc` is replaced by the ISO 3166-1 country code and `$lang` is replaced by the IETF BCP 47 localization identifier.  For example the English version of the static part of the country page for the USA is `genCountryUSen.html`.

In addition to links to popular resources this page is the top level of the hierarchy of pages about a particular country within the site.  As such it has links to site resources such as:

* a link to a list of administrative units immediately below the country level, for example states or provinces.  This is implemented by [DomainsEdit.php](https://github.com/jcobban/Genealogy/wiki/TopLevel-DomainsEdit.php).
* a link to information about censuses of this country.  This is implemented by [genCensuses.php](https://github.com/jcobban/Genealogy/wiki/Census-genCensuses.php).

Next: [genealogy.js](https://github.com/jcobban/Genealogy/wiki/TopLevel-genealogy.js)

