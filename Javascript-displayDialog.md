# function displayDialog(dialog,  templateId,   parms, element, action, defer)

Up: [Common Dialog Support](https://github.com/jcobban/Genealogy/wiki/Javascript-Common-Dialog-Support)

Source: [/jscripts/util.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/util.js)

The function 

| parameter   | contents  |
| ----------- | --------- |
| dialog      | an HTML element to modify and make visible. This is normally a `<div>` element that is initially not visible |
| templateId  | identifier of an HTML element that provides the	structure and constant strings to be laid out in the `dialog`.	Normally this should be a `<form>` element since it will contain at the least one action button. |
| parms       | an object containing values to substitute for symbols (`$xxxx`) in the template. |
| element     | an HTML element used for positioning the dialog for the user.  This is normally the `<button>` for the user to request the dialog. |
| action      | onclick action to set for buttons in the dialog.  If null all buttons default to close the dialog.  If this is an array of function references the actions are applied in order to the `<button>`s in the dialog. If this is a single function reference then it applies to the first button, and any subsequent buttons close the dialog. |
| defer       | if true leave the dialog hidden for the	caller to complete and show.|

Next: [function stopProp(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-stopProp)
