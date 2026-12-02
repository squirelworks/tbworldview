# Build a small book

These steps assume a ToolBook authoring install. They use the 11.5 names: you start at Author level, Insert → New Page keeps the current background, and F3 or View → Reader runs the book. In the earlier tutorial cited on [Reader and Author](reader-and-author.md), New Page is on the Object menu and the level switch is on the Edit menu. The book you end up with is the same idea.

## Make the pages

1. Create a book.
2. On the first page, draw a field. Set its name property to `status`. Draw a button beside it. Keep both on the page. Objects on the background would show on every page that shares it.
3. Open that button's script and enter:

```
to handle buttonClick
    text of field "status" = "Hello"
end buttonClick
```

4. Draw a second button on the same page. Its script:

```
to handle buttonClick
    go to next page
end buttonClick
```

5. Add a page after this one (Insert → New Page in 11.5). Draw a button on the new page. Its script:

```
to handle buttonClick
    go to page 1
end buttonClick
```

The three handlers were written for this guide.

## Run it

Switch to Reader level (F3, or View → Reader). Click the first button. The field should show `Hello`, and you stay on the page. Click the second button. You should land on page 2. Click the button there. You should be back on page 1, with the field still showing `Hello`.

Switch back to Author level to keep editing. Save the book. The file is a `.tbk`.

If the script editor rejects a handler, you are still at Author level. The usual cause is a quote left open, or an `end` that does not match the `to handle` line.

## Give it to someone else

Opening the `.tbk` on another machine needs ToolBook or the runtime that was packaged with the book. Building that package is a separate step (in the 1991 product, a runtime license; in later versions, the native packager). A web export of this book leaves the handlers behind: OpenScript runs in the native engine. See [Open a book today](opening-today.md).
