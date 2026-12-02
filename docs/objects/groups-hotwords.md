# Groups and hotwords

## Groups

A group is an object made of other objects. *COMPUTE!* described it in 1991 as the way to combine anything on the page when the stock buttons and fields were not enough. The group has its own bounds, its own script, and a list of the objects inside it.

Two uses cover most books.

The first is geometric. Several shapes and a caption that should move as one diagram become a group. Selecting the group selects the pile. A script on the group can answer a click that none of the children handled, because an unhandled message walks to the parent. That walk is [Handlers and messages](../openscript/handlers-and-messages.md).

The second is the radio set. Dedmore's reference says radio buttons inside a group are mutually exclusive when `autoRadioButtons` is true. The reader checks one, and the others clear, without a script that walks the set. If you need behavior the automatic set does not give you, you write the script and leave the property off.

His reference also notes that resizing a group notifies the group, not each child, and that a user property on the group can force a DHTML export to flatten the group to one image. The flatten is an export choice. In a native book the children stay children.

## Hotwords

A hotword is a span of text inside a field that acts as a button. *COMPUTE!* called it a special button whose object is a word. The Sofia course notes describe the same thing as ToolBook's hypertext: click the word, run a script, land on another page or another book. The 11.5 user guide's linking tools can wire a hotword without a handwritten handler. A handwritten handler is how the word does something the linker does not offer.

In the Instructor 2004 reference the hotword's parent is the field (or the record field) that contains it. The field's `objects` property is how a script discovers the hotwords inside it. How the word looks is a book setting, `hotwordStyle`, unless that style is `none`, in which case each hotword can be colored on its own. His reference states a per-field ceiling for that edition. Treat the ceiling as that edition's limit, and look it up there if you are packing a page with links. This guide does not repeat the number, because it is exactly the sort of figure that differs by version.

Creating one is an Author-level gesture on a selection inside a field: you mark the word, and you either give it a link or open its script. The menu name moved over the years, the way New Page did. The object you end up with is a hotword either way.

A hotword receives the click messages a button receives, including `mouseEnter` and `mouseLeave`. A common pattern, visible in published student scripts from the 1990s and easy to write yourself, is a handler that changes the word's color when the pointer arrives and puts it back when the pointer leaves. An original version is in the worked examples. It is not required. A hotword with only a "go to this page" link is a finished hypertext.

## Sources

- *COMPUTE!*, May 1991. Groups and hotwords.
- University of Sofia, "Toolbook". Hotwords as hypertext, and the linking tools.
- Denny Dedmore, Instructor 2004 reference (2005). `autoRadioButtons`, hotword parent, `hotwordStyle`. <https://dennydedmore.com/toolbook/index.html>
- SumTotal Systems, *ToolBook 11.5 User Guide* (2012). Hyperlinks on buttons and text.
