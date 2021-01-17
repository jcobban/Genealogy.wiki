# function closeFrame()

Up: [Javascript Programming Guide](https://github.com/jcobban/Genealogy/wiki/Javascript-Programming-Guide)

Source: [/jscripts/util.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/util.js)

`function closeFrame(lastChoice)`

Parameters:
<dl>
  <dt>lastChoice</dt>
  <dd>a string containing a URL.  If specified and there is no page to revert to in the history stack, the page specified by this URL string is displayed. </dd>
</dl>
 
To avoid cluttering up the user's screen the application splits the window vertically into two frames and displays a maximum of two pages at a time.  This function closes the page in the current frame and sets the focus in the frame in the opposite half of the window. 

If the current window is in an &lt;iframe&gt;, which is the case if the page was opened in either the "left" side or the "right" side of the browser window,	then the function blanks out the &lt;iframe&gt; and decreases its `z` coordinate so that it is put "behind" all of the other frames in its half of the browser window.  This makes the page invisible.

If the current window is not an &lt;iframe&gt; but the current contents are the result of a call to `window.openWindow` then the application which did that call is restored from the history.  If there is no page in the history to revert to then it displays the main genealogy entry page, or the page identified by the `lastChoice` parameter if specified.

Otherwise the current window is closed.

Next: [Common Input Validation](https://github.com/jcobban/Genealogy/wiki/Javascript-CommonForm)
