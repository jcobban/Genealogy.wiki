# class Blog
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)


This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Blogs table (Blogs).  Each entry in this table contains a [rich text](https://techterms.com/definition/richtext) message associated with a resource within the site. An instance of class Blog can be associated with any record in any table which has a numeric primary key.  In particular a message can be queued to a particular user by associating the message with the user’s entry in the table of Users by the ‘id’ field, see [class User](https://github.com/jcobban/Genealogy/wiki/class-User). 

## Fields
This record presents the following fields:
* 'idar' with synonym 'id'
* 'bl_index' or 'index' or 'id' or 'blid'
* 'bl_datetime' or 'datetime'
* 'bl_username' or 'username'
* 'bl_table' or 'table'
* 'bl_keyvalue' or 'keyvalue'
* 'bl_text' or 'text'
* 'blogname' or 'title' or 'subject'


### Table of Contents
* [new Blog($parms)](https://github.com/jcobban/Genealogy/wiki/new-Blog)

Next: [new Blog($parms)](https://github.com/jcobban/Genealogy/wiki/new-Blog)

