Up: [Top Level Scripts](https://github.com/jcobban/Genealogy/wiki/Top-Level-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/LocationDialogs.php)

This script obtains the templates for the dialogs which are displayed in response to exceptional conditions while attempting to resolve the name of a location to an instance of [class Location](https://github.com/jcobban/Genealogy/wiki/class-Location) in the Locations (tblLR) table.  The script implements support for locale by choosing the closest matching translation of the temples.  The parameters for this script are passed by `method="get"`:

| parameter | contents |
| --------- | -------- |
| lang      | an locale identifier as specified by [BCP 47](https://tools.ietf.org/html/bcp47) |


Next: [LocationDialogsXML.php](https://github.com/jcobban/Genealogy/wiki/TopLevel-LocationDialogsXML.php)


