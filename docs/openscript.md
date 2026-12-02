# OpenScript

OpenScript is ToolBook's scripting language. It is interpreted, and its syntax is close to English. Code lives in scripts on objects. ToolBook sends a message when something happens — a click, a key, a page change — and a handler in a script can answer that message.

A handler names the message it answers. This one was written for this guide. The shape (`to handle`, the message name, `end` plus that name) is the shape in the 11.5 user guide:

```
to handle buttonClick
    text of field "status" = "Hello"
end buttonClick
```

`buttonClick` is the message ToolBook sends when the button is clicked. The one statement sets the `text` property of a field named `status`. Property assignment with `=` is ordinary OpenScript.

A second handler, also written for this guide, turns the page:

```
to handle buttonClick
    go to next page
end buttonClick
```

`go to page 1` is the same command aimed at a page number. The 11.5 user guide uses `go to page 3` the same way.

If the object that received the message has no handler for it, ToolBook passes the message on. The 11.5 glossary's example walks from a graphic to the page, then the background, then the book, then any system book, then ToolBook itself. A group is the parent of the objects inside it, so a grouped object reaches the group before the page. The first handler that answers the message is the one that runs.

That is why a script on the page or the background can answer a message that no single button handled, and why a system book can supply handlers to every book that uses it.

OpenScript runs in the native engine. A book published to DHTML leaves these handlers behind. The Actions Editor is the later, smaller language that publishes to the web.

The script editor reports a syntax error before the handler can run. Fix the script at Author level and try again at Reader level.

## Sources

- *COMPUTE!*, May 1991. Handlers, messages, and OpenScript described as English-like and interpreted.
- SumTotal Systems, *ToolBook 11.5 User Guide* (2012), "Scripting a Button", the example `go to page 3`, and the glossary entries "Object Hierarchy" and "Parent Object".
- Jeff Rhodes, OpenScript tip, *The EnterPage* 6-04, Platte Canyon, 3 December 2003. Uses `text of` a field, and assigns a property with `=`. <https://www.plattecanyon.com/ep/ep6-04.htm>
- Wikipedia, "ToolBook". OpenScript does not run in DHTML content; the Actions Editor does.
