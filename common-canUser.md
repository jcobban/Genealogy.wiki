# function canUser($action)

Up: [PHP Global Environment](https://github.com/jcobban/Genealogy/wiki/PHP-Global-Environment)

The `function canUser` takes the desired capability to perform as a string parameter and returns `true` if the current user can perform that function.  This searches the string value of the field `auth` for the currently signed on user for a match on the requested token. This always returns true for an administrator, that is a user who has `$user‑>get('auth') == 'yes'`.  It returns false for casual visitors.

Next: [dialogBot](https://github.com/jcobban/Genealogy/wiki/common-dialogBot)