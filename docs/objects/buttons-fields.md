# Buttons, fields, and lists

## Buttons

A button is the object a reader clicks. In the 1991 product, *COMPUTE!* described push buttons, radio buttons, and check boxes, and visual styles that included rectangular, rounded, shadowed, and transparent. Dedmore's later reference treats those as one object type. The look is the `borderStyle` property. You do not pick a different language for a check box than for a push button. You pick a style, and you write a handler if the click should do something.

Useful properties, named in that reference and in the 11.5 user guide's discussion of buttons: `caption` (the words on the button), `name` (how a script finds it), `checked` (for a radio button or check box), `enabled`, `visible`, and the graphic properties if the button shows a picture instead of, or as well as, a caption. A caption can mark one character as a mnemonic by putting `&` in front of it. That is a property trick, documented in his button notes, and it is easy to confuse with `&` used to join strings in a script. They are the same character and different jobs.

A button does nothing until something is attached to it. The attachment can be a hyperlink (the 11.5 guide's linking tools), an Actions Editor sequence, or an OpenScript handler. For a native book, the handler is the one that can do the most. A minimal one is in [Worked examples](../openscript/worked-examples.md).

Radio buttons are a special case of grouping, not of the button type. Dedmore notes that radio buttons inside a group behave as a set — one turns the others off — when the group's `autoRadioButtons` property is true. The group page is where that belongs.

## Fields

A field holds text. The 1991 description already included scrolling fields, bordered fields, transparent fields, and record fields. The Instructor 2004 reference gives the field a long property list: `text`, fonts, alignment, `borderStyle`, `fieldType`, `activated`, scrolling, indents. An author mostly needs four of them.

`name` is how scripts refer to the field. `text` is the characters. `activated`, in that reference, is the switch between a field the reader can type in and a field that instead receives mouse messages (so a click can hit a hotword). When `activated` is false the reader types, and the cursor becomes an I-beam. When it is true, clicking does not edit. Record fields flip this on their own when their `fieldType` becomes a list style.

`fieldType` is how one field object covers several jobs: ordinary text, a single-line entry, a list the reader picks from. The reference is the place to read the legal values for the edition you have. This guide does not freeze a list that later builds may have extended.

A field's script can answer `buttonClick`, key messages, and `enterField` / `leaveField`. Most lesson books never do that. They leave the field as content, and put the behavior on a button or on the page.

## Record fields

A record field is the database-shaped field. It can exist only on a background. Each page that uses the background stores its own text for that field, which is why a form — name, date, a note — can repeat down a book without copying the form. Dedmore's rule for OpenScript is particular, and worth following literally. To read or set the text, talk about the record field as if it were on the page. To change its other properties, talk about it on the background, where the object actually sits.

*COMPUTE!* presented this as a reason to pick ToolBook when the thing being built was half document, half file of records. It is still the clearest use of the background.

## Combo boxes

By the Instructor 2004 edition the reference documents a combo box as its own object: a field-like control with a drop-down list (`dropDownItems` in the property list), an `editable` switch for whether the reader may type, and a `lineCount` for how much of the list shows. It receives `selectChange` when the choice changes, along with the usual click messages. The Actions Editor side of the same reference has a smaller set of events for it ("click", "load page", and so on). If a book is going to be published to DHTML, his note on combo boxes says the web export will not grow or shrink that list after export. Build the list before you export, or keep the book native.

## Sources

- *COMPUTE!*, May 1991. Button kinds, field kinds, record fields.
- SumTotal Systems, *ToolBook 11.5 User Guide* (2012). Buttons, captions, hyperlinks, fields as objects.
- Denny Dedmore, Instructor 2004 reference (2005). `borderStyle`, `activated`, record-field placement, combo boxes. <https://dennydedmore.com/toolbook/index.html>
