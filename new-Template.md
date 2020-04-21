# new Template($filename)

Up: [class Template](https://github.com/jcobban/Genealogy/wiki/class-Template)

The constructor for an instance of Template has one parameter: 

| parameter | Description |
| --- | --- |
| $filename | Is a String.  Typically it is the the name of the document containing the top or common portion of the page.  This may be either the name of a file in the server's file system or the URL of a web-page.  This document contains those portions of the presentation which are represent common look and feel of the site.  An example of this is the file $document_root . '/templates/pageen.html'.   If the string contains a less-than '<' or a dollar sign '$' then the contents are assumed to be the document to be processed rather than the document name.  |

Examples:

`
    $ll              = 'en';
    $template        = new \Templating\Template("$document_root/templates/page$ll.html");
`

This file contains the standard HTML head tag and the page header and footer portions for the genealogy web-site.  It defines a substitution marker 'MAIN' for which each application script will identify an HTML template file containing the  body content of the page using the method `$template->includeSub`.

`
    $template        = new \Templating\Template("http://www.automatedgenealogy.com/census11/District.jsp?did={$this->district}");
`
This loads a web-page and parses it as an HTML document.
Next: [$template->customization()](https://github.com/jcobban/Genealogy/wiki/$template->customization)
