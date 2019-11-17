# FtTemplate::validateLang($value)

Up: [class FtTemplate](https://github.com/jcobban/Genealogy/wiki/class-FtTemplate)

This static method validates that the parameter is a string identifying an internationalization context as defined by Internet [Best Common Practices 47](https://tools.ietf.org/html/bcp47). Such a string consists of an ISO 639-1 language code optionally qualified by a 2 or 3 character ISO 3166-1 country code.  Such a qualifier is used to select the closest implemented match for a page template and a translation table. Note that the method does not validate that the components of the identifier are actually defined by the ISO standards, only that they conform to the abstract syntax.  See [new FtTemplate($include, $dialog)](https://github.com/jcobban/Genealogy/wiki/new-FtTemplate) for information on how this identifier is used to select the template to use for displaying a page.

This method returns a valid BCP 47 code.  If the parameter value is less than 2 characters long this method returns 'en'.  If the string is more than 2 characters long but does not consist of two alphanumeric identifiers separated by a hyphen the method returns the first 2 characters of the string folded to lower case.  Otherwise it returns the parameter value with the first alphanumeric identifier folded to lower case, to conform to [ISO 639](https://www.iso.org/iso-639-language-codes.html) and the second alphanumeric identifier folded to upper case, to conform to [ISO 3166](https://www.iso.org/iso-3166-country-codes.html).

For example:
```
$lang       = FtTemplate::valiateLang('');         // returns 'en'
$lang       = FtTemplate::valiateLang('FR');       // returns 'fr'
$lang       = FtTemplate::valiateLang('es-mx');    // returns 'es-MX'
$lang       = FtTemplate::valiateLang('deu-ot');   // returns 'deu-OT'
$lang       = FtTemplate::valiateLang('en-usa');   // returns 'en-USA'
$lang       = FtTemplate::valiateLang('FR.CAN');   // returns 'fr-CAN'
```

Displays

```
deleted -> gelöscht
Oct -> Okt
```

Next: [class \Templating\TemplateTag](https://github.com/jcobban/Genealogy/wiki/class-TemplateTag)
