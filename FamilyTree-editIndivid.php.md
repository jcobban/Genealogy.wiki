Up: [Family Tree Implementation](https://github.com/jcobban/Genealogy/wiki/Family-Tree-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/FamilyTree/editIndivid.php)

This script displays the main page for editing the attributes of an instance of  [Person](https://github.com/jcobban/Genealogy/wiki/class-Person).
It is invoked by `method='get'` and supports the following parameters.

| parameter      | description  |
| -------------- | ------------ |
| `id` or `idir` | Unique numeric identifier of the instance of `Person`.  For backwards compatibility this can be specified using the 'id' parameter.  If this is 0 it is a request to create a new instance of `Person`. |
| `idcr`	 | When adding a `Person` as a child of a family the parameter supplies the unique numeric identifier of the associated instance of [Child](https://github.com/jcobban/Genealogy/wiki/class-Child). |
| `idmr`	 | When adding a `Person` as a child of a family this parameter supplies the unique numeric identifier of the associated instance of [Family](https://github.com/jcobban/Genealogy/wiki/class-Family).  `parentsidmr` is a synonym for this parameter.  	 |
| `rowid`	 | This is the value of the `id` parameter identifying the row on the associated page displayed by either [editMarriages.php](https://github.com/jcobban/Genealogy/wiki/FamilyTree-editMarriages.php) or [editParents.php](https://github.com/jcobban/Genealogy/wiki/FamilyTree-editParents.php) when the user requests to edit either the Husband/Father or Wife/Mother.  |
| 'fathgivenname' | explicit father's given name |
| 'fathsurname'   | explicit father's surname |
| 'mothgivenname' | explicit mother's given name |
| 'mothsurname'   | explicit mother's surname |
| 'treename'      | name of family tree in which to create the `Person` |
| `lang`          | the requested language of communication as a [BCP 47](https://tools.ietf.org/html/bcp47) identifier. |

To see an example of this page in action go to the [demonstration site](https://www.jamescobban.net/FamilyTree/editIndivid.php).

Next: [Addresses.js](https://github.com/jcobban/Genealogy/wiki/FamilyTree-Addresses.js)




