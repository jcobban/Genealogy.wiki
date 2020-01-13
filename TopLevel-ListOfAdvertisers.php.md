Up: [Top Level Implementation](https://github.com/jcobban/Genealogy/wiki/Top-Level-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/Advertisements/Advertisers.php)

This script implements the interface for displaying the public information about the Advertisers on this site.  Each Advertiser is represented by an instance of [class Advertiser](https://github.com/jcobban/Genealogy/wiki/class-Advertiser).  This script is invoked by `method='get'` for initial display, in particular from the top level [genealogy.php](https://github.com/jcobban/Genealogy/wiki/TopLevel-genealogy.php).  It is also displayed if a client attempts to look at the contents of the `Advertisements` folder on the site.

When invoked by `method='get'`  it supports the following parameters:

| parameter      | description  |
| -------------- | ------------ |
| 'lang'         | the language selection         |

![Display List of Advertisers](https://www.jamescobban.net/Images/ListOfAdvertisers.png)

Related to this is the script [Advertisers.php](https://github.com/jcobban/Genealogy/wiki/TopLevel-Advertisers.php) which is used by an administrator to manage the accounts of each `Advertiser`.

 
Next: [getRecordCommon.php](https://github.com/jcobban/Genealogy/wiki/TopLevel-getRecordCommon.php)
