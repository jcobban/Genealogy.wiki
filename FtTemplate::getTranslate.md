# $template‑>getTranslate()

Up: [class FtTemplate](https://github.com/jcobban/Genealogy/wiki/class-FtTemplate)

This method returns a language-specific instance of Template which includes tables for translating from English to the language selected by the template name passed to the constructor.  These translation templates are kept in the templates library in files “Trantabll.html” where “ll” is the ISO language code.  There are a number of tables in these files:

* $translate[‘Months’] is an array of 3-character month name abbreviations.
* $translate[‘LMonths’] is an array of full month names

Next: [class TemplateTag](https://github.com/jcobban/Genealogy/wiki/class-TemplateTag)
