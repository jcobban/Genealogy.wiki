# $citation->toHTML($lang)

Up: [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation)

This method is used to generate the HTML to represent the contents of the instance of Citation in a report.  The structure of the HTML is defined in the template file `CitationRef**.html`.  This method extracts values from the '`srcdetail`' field based upon patterns which are specific to each source document and substitutes those values into the source specific template.  The logic for a specific source document in this routine matches the layout in the template file.

This method takes one optional parameter:

| parameter | contents  |
| --------- | --------- |
| $lang     | requested language as a BCP47 code.  If this is omitted the default is 'en'. |

```php
    $html     = $citation->toHTML('en-US');
```


Next: [Citation::$intType](https://github.com/jcobban/Genealogy/wiki/Citation::$intType)