# $template->open($filename)

Up: [class Template](https://github.com/jcobban/Genealogy/wiki/class-Template)

This method changes the main template file name and returns true if the parameter $filename identifies an existing file.  It overrides the file name passed to the constructor.  It exists because the original implementation of this class did not pass a parameter to the constructor.  This eliminates the need for $template->main to be a public member of the class and validates the supplied value.

Next: [$template->customization()](https://github.com/jcobban/Genealogy/wiki/$template->fileExists)