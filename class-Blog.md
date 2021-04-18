# class Blog
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Blog.inc)


This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Blogs table (Blogs).  Each entry in this table contains a [rich text](https://techterms.com/definition/richtext) message associated with a resource within the site. An instance of `class Blog` can be associated with any record in any table which has a numeric primary key.  In particular a message can be queued to a particular user by associating the message with the user’s entry in the table of Users by the ‘id’ field, see [class User](https://github.com/jcobban/Genealogy/wiki/class-User). 

## Fields
This record presents the following fields:

| field name    | description | synonyms |
| ------------- | ----------- | -------- |
| 'bl_index'    | index       | 'index' or 'id' or 'blid' |
| 'bl_datetime' | date & time posted    | 'datetime' |
| 'bl_username' | username    | 'username' |
| 'bl_table'    | table name  | 'table' |
| 'bl_keyname'  | key field name | 'keyname' |
| 'bl_keyvalue' | key value   | 'keyvalue' |
| 'bl_text'     | text        | 'text' |
| 'blogname'    | blog name   | 'title' or 'subject' |


### Table of Contents
* [new Blog($parms)](https://github.com/jcobban/Genealogy/wiki/new-Blog)
* [$blog->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Blog::get)
* [$blog->save($xml)](https://github.com/jcobban/Genealogy/wiki/Blog::save)

Next: [class Census](https://github.com/jcobban/Genealogy/wiki/class-Census)
