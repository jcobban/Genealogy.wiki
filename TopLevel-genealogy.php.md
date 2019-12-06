Up: [Top Level Implementation](https://github.com/jcobban/Genealogy/wiki/Top-Level-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/genealogy.php)

This script displays the main entry page to the genealogy services on the site.

When invoked by `method='get'` it supports the following parameter:

| parameter      | description  |
| -------------- | ------------ |
| 'lang'         | the language selection as an [IETF BCP 47](https://en.wikipedia.org/wiki/IETF_language_tag) code       |

This script displays a menu of services, if possible customized to the requested language. The static information is obtained from a template file `genealogy$lang.html` where  `$lang` is replaced by the IETF BCP 47 localization identifier.  For example the English version of the static information on this page is `genealogyen.html`. On 3 Dec 2019 there are versions for English, French, German, and Spanish.

This page will typically have links invoking site services such as:

* [Nominal Index of Individuals](https://github.com/jcobban/Genealogy/wiki/FamilyTree-nominalIndex.php)
* [Family Tree Administration Services](https://github.com/jcobban/Genealogy/wiki/FamilyTree-Services.php)
* [List of Supported Countries](https://github.com/jcobban/Genealogy/wiki/TopLevel-CountriesEdit.php)
* [Links to individual Countries](https://github.com/jcobban/Genealogy/wiki/TopLevel-genCountry.php)
* [Link to Video Tutorials](https://github.com/jcobban/Genealogy/wiki/TopLevel-videoTutorials.php)
* [User Guides](https://github.com/jcobban/Genealogy/wiki/TopLevel-displayPage.php)


See the [example on the demonstration site](https://www.jamescobban.net/genealogy.php?lang=en)

Next: [getRecordCommon.php](https://github.com/jcobban/Genealogy/wiki/TopLevel-getRecordCommon.php)

