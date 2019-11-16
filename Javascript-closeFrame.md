# function function closeFrame()

Up: [Javascript Programming Guide](https://github.com/jcobban/Genealogy/wiki/Javascript-Programming-Guide)

Source: [/jscripts/util.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/util.js)

The function closes the application in the current frame. 

If the current window is in an &lt;iframe&gt;, which is the case if the application was opened in either the "left" side or the "right" side of the browser window,	then the function blanks out the &lt;iframe&gt; and decreases its `z` coordinate so that it is put "behind" all of the other frames in its half of the browser window.  

If the current window is not an &lt;iframe&gt; but the current contents are the result of a call to `window.openWindow` then the application which did that call is restored from the history.

Otherwise the current window is closed.

Next: [Location Services](https://github.com/jcobban/Genealogy/wiki/Javascript-Location-Services)
