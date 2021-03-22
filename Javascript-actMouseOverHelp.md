# function actMouseOverHelp(divName)

Up: [Common Dialog Support](https://github.com/jcobban/Genealogy/wiki/Javascript-Common-Dialog-Support)

Source: [/jscripts/util.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/util.js)

This global function is called on a document element to activate support for popup help.

| parameter | contents |
| --------- | -------- |
| this      | the element for which popup help is to be activated |
| divName   | optionally specify the id attribute value of the division which is to be displayed.  If this is not specified then the division is selected by [function displayHelp()](https://github.com/jcobban/Genealogy/wiki/Javascript-displayHelp) |

For example:
```js
    let message        = form.message;
    let cell           = message.parentNode;
    actMouseOverHelp.call(cell, 'Helpmessage');
```
Next: [function displayDialog(dialog,  templateId,   parms, element, action, defer)](https://github.com/jcobban/Genealogy/wiki/Javascript-displayDialog)
