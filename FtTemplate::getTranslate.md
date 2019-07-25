# $template‑>getTranslate()

Up: [class FtTemplate](https://github.com/jcobban/Genealogy/wiki/class-FtTemplate)

This method returns a language-specific instance of Template which includes tables for translating from English to the language selected by the template name passed to the constructor.  These translation templates are kept in the templates library in files “Trantabll.html” where “ll” is the ISO 689-1 language code.  There are a number of tables in these files:

* `$translate[‘Months’]` is an array of 3-character month name abbreviations.  For example `$translate[‘Months’][3]` contains the abbreviation for the month of March in the target language.
* `$translate[‘LMonths’]` is an array of full month names.   For example `$translate[‘LMonths’][8]` contains the full name of the month of August in the target language.
* `$translate['tranTab']` is an associative array which contains a translation between specific English words and phrases and the equivalent in the target language. For example `$translate['tranTab']['before']` in the French version contains 'avant'.
* `$translate['srcTypes']` is an array containing the descriptions of the types of Source records corresponding to the values of 'idst' in a Source record.
* `$translate['typeText']` is an array containing the descriptions of the citation types  corresponding to the values of 'cittype' in a Citation record.  For example `$translate['typeText'][4]` in the French version contains 'Évenement de Mort'.
* `$translate['eventText']` is an array that provides a translation from an event type to the text  to display to the user  corresponding to the values of 'idet' in an Event record.
* `$translate['personEvents']` is an array that provides a translation from an event type to the text  to display to the user in a selection list of event types, corresponding to the values of 'idet' in an Event record.
* `$translate['marriageEvents']` is an array containing the descriptions of the citation types  corresponding to the values of 'cittype' in a Citation record for events relating to a Family.  For example `$translate['marriageEvents'][37]` in the French version contains 'Licence de Mariage'.
* `$translate['idetTitleText']` is an array that provides a translation from an event type to the text  to display to the user as the heading when editing an event, corresponding to the values of 'idet' in an Event record.


Next: [class \Templating\TemplateTag](https://github.com/jcobban/Genealogy/wiki/class-TemplateTag)
