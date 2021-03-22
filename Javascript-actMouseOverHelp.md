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

The following code is run on every page to initialize popup help support for every input element in every form.
```js
    for(let i = 0; i < document.forms.length; i++)
    {           // iterate through all forms
        let form    = document.forms[i];
        for(let j = 0; j < form.elements.length; j++)
        {       // loop through elements in form
            actMouseOverHelp.call(form.elements[j]);
        }       // loop through elements in form
    }           // iterate through all forms

```
Next: [function displayDialog(dialog,  templateId,   parms, element, action, defer)](https://github.com/jcobban/Genealogy/wiki/Javascript-displayDialog)
