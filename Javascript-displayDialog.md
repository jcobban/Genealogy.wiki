# function displayDialog(dialog,  templateId,   parms, element, action, defer)

Up: [Common Dialog Support](https://github.com/jcobban/Genealogy/wiki/Javascript-Common-Dialog-Support)

Source: [/jscripts/util.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/util.js)

The function displayDialog lays out and makes a modal dialog visible.  It takes the following parameters.

| parameter   | contents  |
| ----------- | --------- |
| dialog      | an HTML element to modify and make visible. This is normally a `<div>` element that is initially not visible |
| templateId  | identifier of an HTML element that provides the	structure and constant strings to be laid out in the `dialog`.	Normally this should be a `<form>` element since it will contain at the least one action button. |
| parms       | an object containing values to substitute for symbols (`$xxxx`) in the template. |
| element     | an HTML element used for positioning the dialog for the user.  This is normally the `<button>` for the user to request the dialog. |
| action      | onclick action to set for buttons in the dialog.  If null all buttons default to close the dialog.  If this is an array of function references the actions are applied in order to the `<button>`s in the dialog. If this is a single function reference then it applies to the first button, and any subsequent buttons close the dialog. |
| defer       | if true leave the dialog hidden for the	caller to complete and show.|

For example:

```
    // ask user to confirm delete
    dialogDiv	= document.getElementById('msgDiv');
    if (dialogDiv)
    {		// have popup <div> to display message in
	displayDialog(dialogDiv,
		      'CitDel$template',
		      parms,
		      this,		    // position relative to
		      confirmDelete,	    // 1st button confirms Delete
		      false);		    // default show on open
    }		// have popup <div> to display message in
``` 
The standard page templates define a shared division which is used by most calls to displayDialog.
```
    <div class="balloon" id="msgDiv">
    </div>
```
A division with `class="balloon"` is not displayed until its display and visibility attributes are altered by functions including `displayDialog`.

The template for the appearance of the dialog is an HTML `<form>` element containing elements describing the dialog with placeholders for values supplied by the third parameter.
```
	  <!-- template for confirming the deletion of a citation-->
	  <form name="CitDel$template" id="CitDel$template">
	    <p class="message">$msg</p>
	    <p>
	      <button type="button" id="confirmDelete$idsx">
			OK
	      </button>
	      <input type="hidden" id="rownum$idsx" name="rownum$idsx"
					value="$rownum">
	      <input type="hidden" id="formname$idsx" name="formname$idsx"
					value="$formname">
			&nbsp;
	      <button type="button" id="cancelDelete$idsx">
			Cancel
	      </button>
	    </p>
	  </form>
```
The template for the dialog is defined in the application specific and language specific template from the common templates directory.  Since the instantiation of a template by [class \Templating\Template](https://github.com/jcobban/Genealogy/wiki/class-Template) also causes placeholders to be replaced by parameter values, it is necessary either to escape the dollar signs in a run-time dialog template, or to load the run-time dialog template directly from the templates directory rather than as an instance of class Template.

If the third parameter is:
```
    var parms	= {"idsx"	: idsx,
		   "rownum"	: idsx,
		   "formname"	: form.name, 
		   "template"	: "",
		   "msg"	: "Are you sure you want to delete this citation?"};
```
then the matching placeholders in the template are replaced in a copy of the template which is inserted into the `<div id="msgDiv">`

The resulting dialog is positioned adjacent to the element passed as the fourth parameter, which is usually a `<button>` used to request the service that the dialog is displayed to permit the user to confirm or supply additional information about.

Dialogs generally have one or more `<button>`s. In particular there must be a button that closes the dialog with no action, but there may be other buttons that take an action.  In the example dialog there is a `<button type="button" id="confirmDelete$idsx">` which requests that the action requested be performed and a `<button type="button" id="cancelDelete$idsx">` which causes the dialog to close without performing the action.  Since the second button performs the default action, the call to displayDialog only supplies the action for the first button.

Next: [function stopProp(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-stopProp)
