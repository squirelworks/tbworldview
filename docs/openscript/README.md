# OpenScript

OpenScript is the language ToolBook runs inside a native book. *COMPUTE!* in May 1991 described it as English-like and interpreted: you can say a great deal, and the book runs it as the reader acts, rather than compiling a separate program. A script is a property of one object. The script is a set of handlers. A handler answers one message.

The shape, which the 11.5 user guide uses and which Dedmore's reference uses, is:

```
to handle buttonClick
    text of field "status" = "Hello"
end buttonClick
```

`to handle` names the message. The lines in the middle run when that message arrives. `end` plus the message name closes the handler. The words in the middle of this one were written for this guide.

OpenScript runs in the native engine. A DHTML export does not take it with the book. The Actions Editor is the smaller language, added in ToolBook 7.1, whose sequences can run natively and in the web export. Dedmore's 2005 reference documents both, side by side, and the Actions Editor column is visibly the shorter one. This guide teaches OpenScript. It names the Actions Editor so you know what you are looking at in a late book, and then leaves it.

The pages:

- [Handlers and messages](handlers-and-messages.md) — what runs, and where the message goes
- [Properties and navigation](properties-and-navigation.md) — setting values, moving through the book
- [Decisions and loops](decisions-and-loops.md) — `if`, `step`, `while`
- [Worked examples](worked-examples.md) — original handlers you can paste

The [example books](../examples/) put the same handlers into a sequence of pages.

Everything in code blocks here was written for this guide. Where a command or a property is used, it is one that Dedmore's Instructor 2004 reference or the 11.5 user guide documents. If a later or earlier edition rejects a line, the script editor is the authority for that edition. The reference itself warns that some functions live in system books and are absent if those books are not bound. The examples below stay with the core language and avoid those functions.

## Sources

- *COMPUTE!*, May 1991. <https://www.atarimagazines.com/compute/issue129/71_Toolbook_proves_obje.php>
- SumTotal Systems, *ToolBook 11.5 User Guide* (2012), "Scripting a Button".
- Denny Dedmore, *OpenScript & Actions Editor Programming Reference Guide*, Instructor 2004, August 2005. <https://dennydedmore.com/toolbook/index.html>
- Wikipedia, "ToolBook". OpenScript only in the native engine; Actions Editor from 7.1. <https://en.wikipedia.org/wiki/ToolBook>
