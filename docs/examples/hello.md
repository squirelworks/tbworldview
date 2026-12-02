# Hello

One page. The reader clicks a button and a field changes. That is enough to prove the level switch, the script editor, and `buttonClick`.

## Build

1. Create a book. You are at Author level.
2. Draw a field on the page. Set its name to `status`. Leave the text empty, or set it to `Waiting`.
3. Draw a button. Set its caption to `Greet`.
4. Open the button's script and enter:

```
to handle buttonClick
    text of field "status" = "Hello"
end buttonClick
```

5. Save the book. The file is a `.tbk`.

## Run

Switch to Reader level. Click Greet. The field should show `Hello`. Click it again. It still shows `Hello`. Switch back to Author level. The field still shows `Hello`, because the text is a property of the field and switching levels does not clear it. If you want the empty field again, clear it at Author level, or add a second button whose handler sets the text back to `Waiting`.

## If it fails

The editor rejects the script: a quote is open, or the `end` line does not say `end buttonClick`.

The click selects the button and the field does not change: you are at Author level. Switch.

The click runs and ToolBook complains it cannot find the field: the field's name is not `status`. Names are the `name` property, not the text you see in the field and not the caption of a button.

## What you have

A native book with one handler. It will not do this in a browser. OpenScript stays in the native engine. Packaging it for someone else's machine is [Publishing](../ecosystem/publishing.md).
