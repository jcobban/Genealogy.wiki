Up: [Family Tree Implementation](https://github.com/jcobban/Genealogy/wiki/Family-Tree-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/FamilyTree/editEvent.php)

This script displays a form for creating or modifying an instance of [Event](https://github.com/jcobban/Genealogy/wiki/class-Event).
It is invoked by `method='get'` it supports the following parameters.

| parameter      | description  |
| -------------- | ------------ |
| type           | a numeric type value as defined by [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation) constants starting with STYPE_.  These constants identify the type of [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) where the details of the event are kept and which specific field names within that record contain the values. |
| idcr	         | Unique numeric identifier of an instance of [Child](https://github.com/jcobban/Genealogy/wiki/class-Person) if the type field indicates that the event information is contained within an instance of Child. |
| ider	         | Unique numeric identifier of an instance of [Event](https://github.com/jcobban/Genealogy/wiki/class-Event) if the type field indicates that the event information is contained within an instance of Event.  This is the preferred implementation, but backwards compatibility with [Legacy Family Tree](https://legacyfamilytree.com/) requires support of other locations. |
| idir	         | Unique numeric identifier of an instance of [Person](https://github.com/jcobban/Genealogy/wiki/class-Person) if the type field indicates that the event information is contained within an instance of Person. |
| idmr	         | Unique numeric identifier of an instance of [Family](https://github.com/jcobban/Genealogy/wiki/class-Family) if the type field indicates that the event information is contained within an instance of Family. |
| idnx	         | Unique numeric identifier of an instance of [Name](https://github.com/jcobban/Genealogy/wiki/class-Name) if the type field indicates that the event information is contained within an instance of Name. |
| idtd	         | Unique numeric identifier of an instance of [ToDo](https://github.com/jcobban/Genealogy/wiki/class-ToDo) if the type field indicates that the event information is contained within an instance of ToDo. |
| givenname      | explicitly supply given name of individual if the value in the associated record is not current. |
| surname        | explicitly supply family name of individual if the value in the associated record is not current. |
| date           | explicitly supply the date of the event if the value in the associated record is not current. |
| descn          | explicitly supply the description of the event if the value in the associated record is not current. |
| location       | explicitly supply the location of the event if the value in the associated record is not current. |
| notes          | explicitly supply the extended notes if the value in the associated record is not current. |
| rownum         | this is the value of the `id=` attribute of a tag, usually a `&lt;div&gt;`, in the page that opened this frame into which values which are altered on this form are passed back to the invoking frame. |
| lang           | the requested language of communication as a [BCP 47](https://tools.ietf.org/html/bcp47) identifier. ]

The attribute `rownum` identifies an actual row in the invoking page.  This script passes this identifier back to the dynamic code of the invoking script along with the changed values, so this script does not need to know how that row is laid out.  See [editIndivid.js](https://github.com/jcobban/Genealogy/wiki/FamilyTree-editIndivid.js) and [commonMarriage.js](https://github.com/jcobban/Genealogy/wiki/FamilyTree-commonMarriage.js) for examples of the invocation.

To see an example of this page in action go to the [demonstration site](https://www.jamescobban.net/FamilyTree/Address.php).

Next: [Addresses.js](https://github.com/jcobban/Genealogy/wiki/FamilyTree-Addresses.js)




