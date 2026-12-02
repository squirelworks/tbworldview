# A checklist

Two pages. The reader cannot leave the first until a check box is on. The second page reveals a note that starts hidden. There is no scoring. A catalog question object, if your version has one, is a larger version of this idea, already wired. Building it by hand shows what that object is doing.

## Page 1

1. Create a book. On the page, draw a field named `prompt`. Set its text to `Read this, then mark the box.`
2. Draw a check box. Name it `seen`. Caption it `I have read this.`
3. Draw a button. Name it `next`. Caption it `Next`. In the property sheet, set `enabled` to false so the book opens with the gate shut.
4. The check box's script:

```
to handle buttonClick
    enabled of button "next" = checked of button "seen"
end buttonClick
```

A check box sets its own `checked` property when the reader clicks it, then sends `buttonClick`. The handler reads the property and opens or closes the gate. Clicking again clears the box and disables Next. If your edition's check box does not check itself at Reader level, set `checked` in the handler before you read it. **Unverified here:** the self-checking behavior is how a check-box style is described in the 1991 product and in later references; confirm it on the version you are running.

5. The Next button:

```
to handle buttonClick
    go to next page
end buttonClick
```

## Page 2

6. Insert → New Page. Draw a field named `secret`. Set its text to `The note was here the whole time.` Set `visible` of that field to false.
7. Draw a button captioned `Show the note`:

```
to handle buttonClick
    visible of field "secret" = true
end buttonClick
```

8. Draw a button captioned `Back to the start`:

```
to handle buttonClick
    go to page 1
end buttonClick
```

## Run

Reader level. Next should refuse you until the box is checked. On page 2 the note is absent until the button runs. Back returns to page 1. The check box is still checked, because you did not clear it, and Next is still enabled, because you did not disable it on `enterPage`. If you want the gate shut again every time the page opens, add an `enterPage` handler on page 1 that sets `checked of button "seen"` to false and `enabled of button "next"` to false.

That last handler is the difference between a demo and a book you would hand someone. State that should reset belongs in `enterPage`, not in the hope that the reader arrives only once.
