# Properties and navigation

A handler does two kinds of work. It changes a property, or it moves the reader. Most of a small book is those two, plus a decision about whether to do them.

## Setting a property

The assignment the 11.5 user guide and Dedmore's reference both use is `=`. The right-hand side is worked out first. The left-hand side receives it. `put ... into` is the other form his examples use for the same job. Either is readable. This guide uses `=` for properties and `put` when the point of the line is "this text goes into that container".

```
text of field "status" = "Ready"
put "Ready" into text of field "status"
```

The two lines do the same thing. Names are quoted when they are names you chose. `this page`, `this book`, `this background`, and `target` are the language's way of pointing at the object involved, not names you invented, so they are not quoted.

Properties you will set in a first book:

- `text of field "somewhere"` — the characters.
- `caption of button "go"` — the words on the button.
- `visible of ellipse "mark"` — true or false. The object stays in the book. The reader can or cannot see it.
- `strokeColor` and `fillColor` of a draw object — a color the edition understands. A name such as `red` works in the editions whose examples use color names; an `rgb` property is the other form in the reference (`rgbStroke`, `rgbFill`). If a color name is rejected, use the form that edition's property sheet writes when you pick the color by hand.
- `checked of button "agree"` — true or false, for a check box.
- `enabled of button "next"` — false while a step is unfinished.

`name of this page` and `name of this book` read names. The book's name, in that reference, is the file path. `pageNumber of this page` is the position in the book.

Strings join with `&`. `&&` joins them and puts a space between. A space on its own is not a join.

```
text of field "where" = "Page " & pageNumber of this page
```

## Asking the reader

`request` shows a message. `request "Saved."` is a notice. `request "Keep going?" with Yes or No` is a question, and the answer lands in `it`. The 11.5 user guide uses that pattern. Compare `it` to the button the reader pressed.

`ask` is the dialog with a box the reader types into. Dedmore's reference says the typed text is placed in `it` if they confirm, and that `it` is null if they cancel. Read `it` on the next line. Do not assume it survives a later `request`, which also uses `it`.

```
ask "Which city?"
if it is not null
    text of field "city" = it
end if
```

That handler was written here. His reference has its own ask examples; they are not these lines.

This guide does not cover the password form of `ask`. It is a different dialog, documented in his reference, and it is not needed to learn the language.

## Moving

The navigation commands the 11.5 user guide shows:

```
go to next page
go to previous page
go to page 3
```

A quoted name aims at a page you named:

```
go to page "notes"
```

`go to page 3` is the form in the user guide, aimed at a page number. Names survive reordering better than numbers. Numbers are fine in a book you are still arranging and have not named.

Transitions — wipes, zooms — exist. The Sofia notes mention them, and Dedmore's reference documents effect arguments on later helper functions that live in system books. A first book does not need a transition. `go to next page` is the whole idea.

To open on a page other than page 1, the reference points at `defaultPage` of the main window rather than a navigation buried in a handler. See [Pages, backgrounds, books, viewers](../objects/pages-viewers.md).

## Showing a viewer

`show` is a command his reference uses for viewers and palettes. Closing the viewer that is up is `close this window`, on a button in the page that viewer is showing. A book that never creates a second window never needs either line.

## Sources

- SumTotal Systems, *ToolBook 11.5 User Guide* (2012). `request` with Yes or No, `go to next page`, `go to page 3`, property assignment.
- Denny Dedmore, Instructor 2004 reference (2005). `=`, `put`, `&`, `&&`, `ask` and `it`, `visible`, color properties, `show`, `close this window`.
- University of Sofia, "Toolbook". Transitions and the script recorder, as features of the era that course describes.
