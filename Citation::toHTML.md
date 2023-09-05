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

If the `srcdetail` contains the text 'https://' or 'http://' then the value of `srcDetail` with the URL removed is enclosed in the hyperlink described by the text starting with 'http'.  For example:

1. FamilySearch.org generates citations like: "England Births and Christenings, 1538-1975," index, FamilySearch (https://familysearch.org/pal:/MM9.1.1/N5NC-Y9D : accessed 21 January 2015) ...
1. Newspaper citations where the newspaper has been digitized may look like: 5 Oct 1905, page 1 https://www.canadiana.ca/view/oocihm.N_00227_190301/1167 
1. Citations where an image is available on Ancestry.com may look like: st james, taunton, page 90 https://www.ancestry.ca/imageviewer/collections/60857/images/engl78030_d-p-tau-ja-2-1-17_m_00091
1. Citations consisting only of a URL with no other `srcDetail` present the URL as the value associated with the link. For example http://geneofun.on.ca/cems/on/ONGRY10920

For clarity in maintenance instead of checking for specific values of the numeric key of the associated instance of [class Source](https://github.com/jcobban/Genealogy/wiki/class-Source) this method selects the template using the name of the instance of Source.

If the source name is "Birth Register, CA, Ontario" the `srcDetail` field is expected to contain a registration year and sequential number within that year as assigned by the Ontario Registrar of Vital Statistics.  Some early records use a volume number, page number, and column.  The class implements an algorithm to identify the associated instance of [class Birth](https://github.com/jcobban/Genealogy/wiki/class-Birth) which contains the transcription of that record, and a link to the original image.

If the source name is "Canadian Military Records" then the template depends upon the contents of the `srcDetail` field:

1. If the `srcdetail` contains the text '`idNumber=<integer>`' or '`idNumber <integer>`' then the value of `srcDetail` is enclosed in a hyperlink to the associated documents at [Library and Archives of Canada](https://library-archives.canada.ca/eng).
1. If the `srcdetail` contains the text '`<integer>`' then the value of `srcDetail` is enclosed in a hyperlink to the documents in the veterans of the First World War database at [Library and Archives of Canada](https://library-archives.canada.ca/eng) assuming the number is the regimental number.

Otherwise if there is no defined algorithm for constructing the associated URL from the `srcDetail` it is presented without a hyperlink.

Next: [Citation::$intType](https://github.com/jcobban/Genealogy/wiki/Citation::$intType)