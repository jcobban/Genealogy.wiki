# PHP Programming Guide
This section of the documentation describes how to write a PHP script to display an application specific page.
In order that all of the pages on the site have a similar appearance the logical structure of the common header portion is implemented by a common template.  One of the objectives of using a template is to support communicating with users in their language of choice.  The preferred language of communication is identified to the application by the parameter lang, whether passed in the URL for requests which do not alter the state of the database, or as the value of a field passed by method=POST for requests which do alter the database.  The value of this attribute is the ISO 639-1 2-character language code. Therefore the script must have obtained the value of this parameter before invoking the template engine.  Since most scripts have other parameters all of the parameter values are typically collected by code which looks like:
```php
    foreach($_GET as $key => $value)
    {			    // loop through all parameters
        switch(strtolower($key))
        {		    // act on specific parameters
            case 'lang':
    	    {
    	       if (strlen($value) >= 2)
    		    $lang	= strtolower(substr($value,0, 2));
    	        break;
    	    }               // lang
            // check other parameters ... 
        }		    // act on specific parameters
    }			    // loop through all parameters
```
Note that it is not desirable to validate and issue error messages in this loop because the language of communication has not yet been identified and the language-specific text of any such messages should be defined in the language specific template.  So, for example, the ISO language code is merely collected here and not validated.  Note that there is not currently support for context specific language codes. A country code specification may be included,  for example “lang=en-US” or “lang=fr-CA” or “lang=es-MX”, but the country code is currently ignored.

All scripts invoke this common template by creating an instance of the FtTemplate class:
```php
 $template	        = new FtTemplate("PageName$lang.html");
```
Where "PageName" is the name of the application specific template.  The class FtTemplate is an extension of class Template to implement specific functionality related to the Family Tree application. See class FtTemplate or the source code file Template.inc for details.  The client's requested language is passed in the template name. The language specific template does not need to already exist. If it has not been defined then the English version of the template is used.  On November 29, 2018 there were base templates, defining the appearance of the common page header, for English, French, German, and Spanish.

The header section displayed for the site can be customized in the base template. The distributed version has three columns:
1. The left column displays a menu button, which looks like a stack of three thick lines.
2. The next column is reserved for advertising.
3. If there is sufficient room then social media links are displayed.
3. The right hand column displays the logo of the site.  

![Common Page Header Appearance](https://www.jamescobban.net/Images/PageHeaderNew.png)