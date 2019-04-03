# new Template($filename)

Up: [class Template](https://github.com/jcobban/Genealogy/wiki/class-Template)

The constructor for an instance of Template has one parameter: 

| parameter | Description |
| --- | --- |
| $filename | is a String containing the name of the file containing the top or common portion of the page.  This file contains those portions of the presentation which are represent common look and feel of the site.  An example of this is the file $document_root . '/templates/pageen.html'.  This file contains the standard HTML head tag and the page header and footer portions for the genealogy web-site.  It defines a substitution marker 'MAIN' for which each application script will identify an HTML template file containing the  body content of the page using the method $template->includeSub. |

Next: [$template->customization()](https://github.com/jcobban/Genealogy/wiki/$template->customization())
