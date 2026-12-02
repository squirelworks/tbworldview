# A three-page tour

Three pages, one background, navigation that lives on the background, and a title on each page that fills in when the page opens. This is the shape of a short lesson that has no questions in it: chrome on the background, content on the page.

## The background

1. Create a book.
2. On the first page, switch to the background (the 11.5 guide's view controls; the command is the one that edits the background rather than the page). Draw two buttons there. Caption them `Next` and `Back`.
3. Draw a field on the background. Name it `where`. This is the title line every page will share.
4. The Next button's script:

```
to handle buttonClick
    go to next page
end buttonClick
```

5. The Back button's script:

```
to handle buttonClick
    go to previous page
end buttonClick
```

6. Switch back to the page. Do not put those buttons on the page, or only page 1 will have them.

## The pages

7. On page 1, draw a field on the page (not the background). Name it `body`. Type a sentence into it at Author level: `First stop.`
8. Open the page script, not the field's script:

```
to handle enterPage
    text of field "where" = "Page " & pageNumber of this page
end enterPage
```

9. Insert → New Page, so the new page keeps this background. You should see Next, Back, and the empty title field. Draw a `body` field on this page too, with the text `Second stop.` Put the same `enterPage` handler in this page's script.
10. Add a third page the same way. Body text: `Last stop.` Same page handler.

Copying the handler three times is deliberate. A shared script, or one handler higher on the message path, can hold it once. Three copies are easier to see while you are learning which object owns the script. When you are tired of the copies, move the handler. `enterPage` is delivered to the page. A single copy on the background works only if the page does not handle the message and passes it up. Test that before you delete the copies.

## Run

Reader level. The title field should show `Page 1`. Next should land on page 2, and the title should change, because that page's `enterPage` ran. Back from page 1 has no previous page. ToolBook will tell you, or the book will stay. Either is acceptable in this exercise. A polished Next disables itself on the last page: inside `enterPage`, set `enabled of button "Next"` from whether `pageNumber of this page` equals `pageCount of this book`. `pageCount` is a book property in the Instructor 2004 reference. Add that after the three pages turn reliably.

## What this is for

The background is the part of the metaphor people skip, and then they copy a navigation bar onto every page by hand. This book is the other way. The content fields are the only objects that differ.
