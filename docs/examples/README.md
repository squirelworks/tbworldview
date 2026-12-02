# Example books

Four small books. Each one is a sequence you can build at Author level in a ToolBook authoring install. The handlers were written for this guide and match the ones in [Worked examples](../openscript/worked-examples.md). Menu names follow ToolBook 11.5: you start at Author level, Insert → New Page keeps the background, and F3 or View → Reader runs the book. The Kenyon tutorial's earlier menus are noted in [Reader and Author](../design/reader-author.md).

Build them on the page, not the background, except where a step says the object is shared. An object on the background shows on every page that uses that background.

- [Hello](hello.md) — one page, one field, one button
- [A three-page tour](tour.md) — shared navigation, a page title that fills itself in
- [A checklist](checklist.md) — a gate, then a reveal
- [A short hypertext](hypertext.md) — hotwords between pages

Save each as its own `.tbk`. None of them calls a system book, scores a question, or publishes to the web. They are native books, run at Reader level.

If the script editor rejects a handler, fix it before switching levels. If the click does nothing, you are probably still at Author level.
