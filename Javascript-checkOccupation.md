# function checkOccupation()

Up: [Common Form Handling](https://github.com/jcobban/Genealogy/wiki/Javascript-CommonForm)

Source: [/jscripts/CommonForm.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/CommonForm.js)

The function `checkOccupation` may be assigned as the value of the `checkfunc` attribute of an input element.  It is called when the value of the element is changed to validate that the value contains only characters that are valid in an occupation.

```js
// in initialization
      inputelement.checkfunc       = checkOccupation;
```

Next: [function checkOccupation()](https://github.com/jcobban/Genealogy/wiki/Javascript-checkAddress)

