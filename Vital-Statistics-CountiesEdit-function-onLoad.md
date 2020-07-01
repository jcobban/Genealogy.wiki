# Vital Statistics CountiesEdit function onLoad()

Up: [CountiesEdit.js](https://github.com/jcobban/Genealogy/wiki/Vital-Statistics-CountiesEdit.js)

Source: [/Canada/CountiesEdit.js](https://github.com/jcobban/Genealogy/blob/master/Canada/CountiesEdit.js)

`function onLoad` is called when the CountiesEdit page has been loaded from the server to activate the dynamic functionaity of the page.

`this` is a reference to the window.

| element name/id | action |
| --------------- | ------ |
| Add             | Add click action [addCounty](https://github.com/jcobban/Genealogy/wiki/Vital-Statistics-CountiesEdit-function-addCounty). |
| CodeXXX         | set popup help division "HelpCode". |
| NameXXX         | set popup help division "HelpName". Add default change event action. |
| StartYearXXX    | set popup help division "HelpStartYear". |
| EndYearXXX      | set popup help division "HelpEndYear".   |
| DeleteXXX       | set popup help division "HelpDelete".  Add click action [deleteCounty](https://github.com/jcobban/Genealogy/wiki/Vital-Statistics-CountiesEdit-function-deleteCounty) |
| EditTownshipsXXX | set popup help division "HelpEditTownships".  Add click action [showTownships](https://github.com/jcobban/Genealogy/wiki/Vital-Statistics-CountiesEdit-function-showTownships). |
|EditLocationXXX  | set popup help division "HelpEditLocation".  Add click action [editLocation](https://github.com/jcobban/Genealogy/wiki/Vital-Statistics-CountiesEdit-function-editLocation). |

In the above "XXX" represents the identifier code of the county within the state or province.

Next: [function changeCode(ev)](https://github.com/jcobban/Genealogy/wiki/Vital-Statistics-CountiesEdit-function-changeCode)
