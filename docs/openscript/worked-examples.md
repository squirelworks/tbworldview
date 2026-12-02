# Worked examples

Each handler below was written for this guide. They use `buttonClick`, `enterPage`, `leavePage`, `mouseEnter`, `mouseLeave`, `request`, `ask`, `go to`, property assignment, `if`, `step`, and `forward`, which are documented in the 11.5 user guide or in Dedmore's Instructor 2004 reference. Paste one onto the object named in the heading. Switch to Reader level to run it.

The books in [Example books](../examples/) assemble several of these into a `.tbk` you could actually build.

## A button that fills a field

Object: a button. Also on the page: a field named `status`.

```
to handle buttonClick
    text of field "status" = "Hello"
end buttonClick
```

## A button that turns the page

```
to handle buttonClick
    go to next page
end buttonClick
```

The return trip, on the next page:

```
to handle buttonClick
    go to previous page
end buttonClick
```

Aimed at a page you named `notes`:

```
to handle buttonClick
    go to page "notes"
end buttonClick
```

## Yes or no

```
to handle buttonClick
    request "Show the notes?" with Yes or No
    if it = yes
        go to page "notes"
    end if
end buttonClick
```

`it` is the button the reader pressed. If they press No, the handler ends and the page stays.

## A typed answer

```
to handle buttonClick
    ask "What should the title say?"
    if it is not null
        text of field "title" = it
    end if
end buttonClick
```

Cancel leaves `it` null, so the field is left alone.

## When the page opens

Object: the page script, not a button.

```
to handle enterPage
    text of field "where" = "Page " & pageNumber of this page
end enterPage
```

## When the page closes

```
to handle leavePage
    text of field "trace" = "Left page " & pageNumber of this page
    forward
end leavePage
```

`forward` lets the rest of the leave still happen. The trace field has to be somewhere the next page can show, or on the background, if you want to see the sentence after you arrive. A field that lives only on the page you just left will have been updated, and then hidden by the turn.

## A shape that reacts to the pointer

Object: an ellipse, or any draw object, named or unnamed. `self` would be natural here; the reference talks about `target` as the object the message was sent to. Using the object's name keeps the example obvious.

```
to handle mouseEnter
    strokeColor of ellipse "ring" = red
end mouseEnter
```

```
to handle mouseLeave
    strokeColor of ellipse "ring" = black
end mouseLeave
```

If `red` is rejected, set the color once by hand at Author level and read back the form the property sheet stored.

## Show and hide

A button, and an ellipse named `mark` that starts with `visible` false.

```
to handle buttonClick
    if visible of ellipse "mark" = true
        visible of ellipse "mark" = false
    else
        visible of ellipse "mark" = true
    end if
end buttonClick
```

## A gate on the next page

The Next button stays disabled until a check box named `read` is checked. Put this on the check box, or on a button labeled "I have read this".

```
to handle buttonClick
    checked of button "read" = true
    enabled of button "next" = true
end buttonClick
```

At Author level, set `enabled` of `next` to false before you test, or the gate is already open. A check box sets `checked` when the reader clicks it at Reader level, if its style is a check box. The handler can read that property by name:

```
to handle buttonClick
    enabled of button "next" = checked of button "read"
end buttonClick
```

## A short count

```
to handle buttonClick
    put "" into text of field "ticks"
    step n from 1 to 4
        text of field "ticks" = text of field "ticks" & n & " "
    end step
end buttonClick
```

The field shows `1 2 3 4 ` with no pause between digits. It is a loop demo, not a timer.

## A hotword that jumps

Object: the hotword, after you have marked the word at Author level.

```
to handle buttonClick
    go to page "definition"
end buttonClick
```

Color on the way in and out uses the same `mouseEnter` / `mouseLeave` pair as the ellipse, aimed at the hotword's name.

## Sources

- SumTotal Systems, *ToolBook 11.5 User Guide* (2012). Handler shape, `request` with Yes or No, `go to next page`, `go to page` with a number.
- Denny Dedmore, Instructor 2004 reference (2005). Message names, `ask`, `it`, `visible`, `strokeColor`, `checked`, `enabled`, `forward`, `step`, `&`, `pageNumber`.
