# Decisions and loops

OpenScript has the ordinary structures. Dedmore's reference documents them with an Actions Editor column beside the script form, which is a useful reminder: a lot of what a late training book does in the Actions Editor is an `if` or a small loop an earlier author would have written by hand.

## if

```
to handle buttonClick
    if text of field "city" = "Lisbon"
        text of field "note" = "On the coast."
    else
        text of field "note" = "Look it up."
    end if
end buttonClick
```

`end if` is the closer the 11.5 user guide uses. Comparisons in the reference include `=` and `<>`. `is not` is the same test as `<>`. String comparison, in that reference, does not care about case. `"Lisbon"` and `"lisbon"` match.

A comparison is also an expression. His notes show a comparison assigned into a check box (`checked of button "..."`). You can write that. An `if` is easier to read until the line is doing something the `if` cannot.

Nested `if` works. A handler that nests three deep is usually three handlers, or a field that should have been a set of radio buttons.

## step

`step` walks a number from a start to an end. The reference uses `step k from 1 to 10` and `increment`. The closer that matches `end if` and the `end while` in the same reference is `end step`.

```
to handle buttonClick
    put "" into text of field "ticks"
    step n from 1 to 4
        text of field "ticks" = text of field "ticks" & n
    end step
end buttonClick
```

After it runs, the field holds `1234`. `increment` and `decrement` change a variable by one when you would rather not write `n = n + 1`. Declare the variable the way the edition expects if you use one; a field's text is enough storage for the examples in this guide, and it has the advantage that you can see it.

## while

`while` repeats as long as a condition holds. The reference contains `end while`. Use it when the number of times is not known, and give it a way to finish. A `while` that waits for a click without ever returning will sit in the handler, and Reader level will look frozen. Clicks are messages. They are not something a tight loop should wait for. If you need "until the reader is done", you want another `buttonClick`, not a loop.

```
to handle buttonClick
    put 1 into n
    while n < 4
        text of field "ticks" = n
        increment n
    end while
end buttonClick
```

The field ends on the last value the condition allowed. There is no pause between steps unless you add one. For a pause, the product has wait commands in the reference. A first book can do without them.

## forward, break, and stopping

`forward` continues the message to the next object. It is not a loop tool. `break` leaves a structure early; the reference shows forms such as `break to system` for abandoning a handler's work. You will not need `break` for the example books. If a handler has become a puzzle of breaks, split it.

## Shared scripts

The property lists in Dedmore's reference include `sharedScript` on the objects that can hold one. A shared script is a script several objects use, so a fix happens once. It is the right tool when twelve hotwords should do the same thing with a different target. It is the wrong tool on the first day. Write the handler on the object until a second object needs the same lines.

## Sources

- Denny Dedmore, Instructor 2004 reference (2005). `if`, `step`, `while`, `end while`, `=`, `<>`, `is not`, case-insensitive strings, `increment`, `break to system`, `sharedScript`.
- SumTotal Systems, *ToolBook 11.5 User Guide* (2012). `end if` in the button-script example.
