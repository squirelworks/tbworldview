# Handlers and messages

ToolBook is event-driven in the sense *COMPUTE!* used in 1991. The book waits. The reader clicks, types, or turns a page. ToolBook sends a message to the object involved. If that object's script has a handler for the message, the handler runs.

## The messages authors actually write

Dedmore's Instructor 2004 reference lists, per object type, the messages that type can receive. These are the ones a first book needs. The names are his list; the descriptions are this guide's.

A click on a button, hotword, field, or draw object:

- `buttonClick` — the reader pressed and released on the same object. This is the one to handle.
- `buttonDown`, `buttonUp` — the two halves of that click, if you need them apart.
- `buttonDoubleClick`
- `rightButtonDown`, `rightButtonUp`, `rightButtonDoubleClick` — the other button.

The pointer:

- `mouseEnter`, `mouseLeave` — the pointer crossed onto the object, or left it.

The keyboard, on an object that has the focus:

- `keyDown`, `keyUp`, `keyChar`

Arriving and leaving:

- `enterPage`, `leavePage` — the page is shown, or is about to be left.
- `enterBook`, `leaveBook`
- `enterBackground`, `leaveBackground` — delivered to the current page, despite the names. See [Pages, backgrounds, books, viewers](../objects/pages-viewers.md).
- `enterField`, `leaveField`, and the record-field pair `enterRecordField`, `leaveRecordField`

A combo box adds `selectChange` when the choice changes.

`idle` is on the book's wider message list in that reference: the system has nothing else to do. It is easy to make a book sluggish with it. Leave it alone until you have a reason.

`make` and `destroy` fire when an object is created or destroyed. Useful in a book that builds objects from a script. Not useful on the first afternoon.

## Where an unhandled message goes

The 11.5 glossary's example of the object hierarchy sends an unhandled message from a graphic to the page, then the background, then the book, then any system book, then ToolBook itself. A group is the parent of the objects inside it, so a grouped object reaches the group before the page. The first handler that answers the message is the one that runs.

That is why a script on the page can catch a click that no button handled, and why a system book can supply a handler every book shares. It is also why a handler you forgot about, higher up, can run when you expected silence.

If your handler runs and the product's own behavior for that message should still run, pass the message on with `forward`. Dedmore's page notes say this explicitly for `leavePage`: the product sets some of its own state as the page closes, and a handler that does not forward skips that. `forward` is the last line of the handler when you mean "I did my part, continue".

## Comments and long lines

In the reference, `--` starts a comment for the rest of the line. A trailing `\` continues a statement onto the next line. You rarely need the continuation in a short handler. You will want the comment the moment a handler does two things.

```
to handle buttonClick
    -- The label is the city the reader just confirmed.
    text of field "city" = "Lisbon"
end buttonClick
```

## What a handler should not be

One handler that knows every page in the book, and a page script that is a copy of that handler with one string changed, are the two shapes that get old fast. Put the thing that is true of one button in that button. Put the thing that is true of every page on this background in one place on the path — the page, if the message arrives there, or the background, if the message is passed up. The example books keep each handler short on purpose.

## Sources

- *COMPUTE!*, May 1991. Messages and handlers.
- SumTotal Systems, *ToolBook 11.5 User Guide* (2012), glossary entries "Object Hierarchy" and "Parent Object".
- Denny Dedmore, Instructor 2004 reference (2005). Per-type message lists, `forward` on `leavePage`, comments, line continuation.
