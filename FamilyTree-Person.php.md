Up: [Family Tree Implementation](https://github.com/jcobban/Genealogy/wiki/Family-Tree-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/FamilyTree/Person.php)

This script displays the main page for a [`Person`](https://github.com/jcobban/Genealogy/wiki/class-Person).  This page is intended to look as much as possible like a page from a traditional family history with a textual account of the `Person`'s life and footnotes.  Each other `Person` referenced from the text is defined as a hyper-link to the page for that `Person`.

When invoked by `method='get'` it supports the following parameters.

| parameter      | description  |
| -------------- | ------------ |
| 'idir'         | unique numeric identifier of the Person, or   |
| 'userref'      | unique user assigned string reference to the Person    |
| 'lang'         | the language selection as a [BCP 47](https://tools.ietf.org/html/bcp47) identifier.        |

To see an example of this page in action go to the [demonstration site](https://www.jamescobban.net/FamilyTree/Person.php?idir=60239&lang=en).

The title of the page contains the name and birth and death dates of the individual. Note that if you are not an "owner" of the record for the individual and the person is still living, or lived recently, the dates are privatized and most other details about the individual are suppressed.

The body of the page consists of four sections, two of which are only displayed if the the current user is authorized to access those functions
    
A textual report on the individual. This contains:

1. The names of the parents of the individual, if known, which are displayed as links to the individual web pages of the parents.

2. A list of known facts about the individual starting with when and where the person was born, events during their life, and ending with their death and burial.

3. For each spouse or partner the name of the spouse is a link to the spouse's web page presented along with information about their relationship including the date and place of marriage if known.

4. A list of known facts about the spouse in the same format as for the current individual. If known the names of the parents of the spouse are presented, also as links.

5. A list of the children from the relationship, if any, with their birth and death dates. The entry for each child is a link to the page for details about that child. 

The presentation of each individual event is controlled by a table of templates in `$template['eventStmt']` which is an instance of `class TemplateTag` that provides a translation from an event type to the layout of the sentence which is displayed in the anecdotal text portion. For each event type this table provides a string which contains language specific text plus insertion points for inserting information from the database identified as follows:

| substitution key      | contents substituted  |
| --------------------- | --------------------- |
| `$Pronoun`            | "He" or "She" in the target language |
| `$reflexivePronoun`   | "himself" or "herself" in the target language |
| `$possesivePronoun`   | "his" or "hers" in the target language |
| `$onDate`             | date of the event in the target language |
| `$Location`           | the place where the event took place|
| `$atLocation`         | the place where the event took place preceded by an appropriate preposition in the target language. |
| `$Description`        | the contents of the `description` field |
| `$Temple`             | the name of the LDS temple where the event took place |
| `$Notes`              | the contents of the `notes` field |
| `$Citations`          | an HTML string of comma separated superscript numbers for reference to footnotes |
    
Each link to another individual in the tree is also a mouse "hot-spot". If you hold the mouse over the name of the individual for two seconds, a bubble pops up with additional information about the individual. This avoids the requirement to actually follow the link to further identify the individual.
   
Extended support is provided for any location addresses that appear as part of the description of an event. If you hold the mouse cursor over any location address a dialog pops up that contains additional information about the location, and a button that you can click on to view a map of the location.

Extended support is provided for any cause of death descriptions that appear as part of the description of a death. If you hold the mouse cursor over a a cause of death a dialog pops up that contains additional information about the cause of death such as explanations of unfamiliar or obsolete medical terms.

A **Descendant Report** button is provided that permits you to view an outline report on the descendants of this individual. This report is presented in the right half of the window. The keyboard shortcuts for this are Alt-D and Alt-Shift-D.

An **Ancestor Report** button is provided that permits you to view an outline report on the ancestors of this individual. This report is presented in the right half of the window. The keyboard shortcuts for this are Alt-A and Alt-Shift-A.

A **Relationship Calculator** button is provided to a tool to determine the family relationship between the current individual and any other individual in the database. This report is presented in the right half of the window. The keyboard shortcuts for this are Alt-R and Alt-Shift-R.
    
A graphical button is provided to display a graphical representation of three generations of the family to which this individual belongs including his/her parents and children This is presented in a new browser tab.

If you are signed on, and you are an authorized owner of the individual record, there is a Edit this individual button to present a dialog for editing the individual record. This is presented in a new browser tab. The keyboard shortcut for this is Alt-Shift-E.
    
A list of blog entries, if any, revealing any thoughts other visitors have had about this individual. If you are signed on to the site, then you are given the opportunity to add a message to the blog, by entering it in the WYSIWYG editor field and clicking on the Post Blog button. This editor field permits you to control the presentation of the information you enter, to include images, and to specify hyperlinks. The keyboard shortcuts for this are Alt-B and Alt-Shift-B.
    
Footnotes documenting the sources from which the information on this web page was collected. References to these footnotes are indicated by superscript numbers in the body text. In many cases the page number information is itself a hyperlink to a transcription of the original document, which may in turn include the ability to see an image of the original document.
    
Each link to a master source is also a mouse "hot-spot". If you hold the mouse over the name of the source for two seconds, a bubble pops up with additional information about the source. This avoids the requirement to actually follow the link to further identify the individual.

Next: [relationshipCalculator.js](https://github.com/jcobban/Genealogy/wiki/FamilyTree-relationshipCalculator.js)

