Up: [Census Implementation](https://github.com/jcobban/Genealogy/wiki/Census-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/database/genCensuses.php)

This script displays the top level of the hierarchy of information about Censuses for a particular country. You get to this page from [genCountry.php](https://github.com/jcobban/Genealogy/wiki/TopLevel-genCountry.php) which is the page which displays a summary of available resources for a particular country.

Parameters (passed by method=get):

| Name          | Description   |
| ------------- | ------------- |
| cc       	| ISO 3166-1 2-character country code.  If this is omitted the information for Canada, code 'CA', is displayed. |
| lang		| IETF BCP 47 localization identifier including the language.  The default is English, code 'en'.	|

The information displayed and how it is displayed is controlled  by a template which is selected based upon the two parameters and whether or not the user is signed on as a user who has permission to update the Censuses or is a casual visitor who can only search the database.  An example is the display for an authorized user to the US censuses.  The script looks for a template which matches both on country code and language. If there is no complete match it looks for an English template for the country.  If there is still no match it selects the template "`genCensuses__en.html`".

![Top Page of the US Census Hierarchy](https://www.jamescobban.net/Images/genCensusesUSA.png)

The links from this page take you to more specific information.  In particular the link "Update/Display Censuses Table" takes you to the top of the hierarchy of administration tools which is implemented by the script [EditCensuses.php](https://github.com/jcobban/Genealogy/wiki/Census-EditCensuses.php).  Each of the other links takes you to the top page for viewing and transcribing information about a specific census, which is implemented by the script [CensusUpdateStatus.php](https://github.com/jcobban/Genealogy/wiki/Census-CensusUpdateStatus.php).

Next: [getCitationForImageXml.php](https://github.com/jcobban/Genealogy/wiki/Census-getCitationforImageXml.php)

