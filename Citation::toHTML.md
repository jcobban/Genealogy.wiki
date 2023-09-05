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

If the `srcdetail` contains the text 'https://' or 'http://' then the value of `srcDetail` with the URL removed is enclosed in the hyperlink described by the text starting with 'http'.

For clarity in maintenance instead of checking for specific values of the numeric key of the associated instance of [class Source](https://github.com/jcobban/Genealogy/wiki/class-Source) this method selects the template using the name of the instance of Source.

If the source name is "Canadian Military Records" then the template depends upon the contents of the `srcDetail` field:

1. If the `srcdetail` contains the text 'idNumber=<integer>' or 'idNumber <integer>' then the value of `srcDetail` is enclosed in a hyperlink to the associated documents at [Library and Archives of Canada](https://library-archives.canada.ca/eng).
1. If the `srcdetail` contains the text '<integer>' then the value of `srcDetail` is enclosed in a hyperlink to the documents in the veterans of the First World War database at [Library and Archives of Canada](https://library-archives.canada.ca/eng) assuming the number is the regimental number.
1. Otherwise if there is no explicit associated URL then the text is presented without a hyperlink.

Next: [Citation::$intType](https://github.com/jcobban/Genealogy/wiki/Citation::$intType)