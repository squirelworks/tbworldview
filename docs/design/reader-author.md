# Reader and Author

ToolBook has two working levels, and the product was honest about them in a way a lot of development tools are not. You are either building the book or running it.

Author level is the workshop. You create pages, draw objects, set properties, and write scripts. Palettes, the tool bar, and (in later versions) the Catalog and the Book Explorer are Author-level tools. A new session starts here. The 11.5 user guide says so.

Reader level is the book as a reader meets it. Buttons send messages. Fields take typing, or refuse it, according to their properties. Navigation runs. You use the same level to test while you are still the author. The guide's advice is the obvious one: build a piece, switch, click it, switch back.

In ToolBook 11.5 the switch is F3, or Author / Reader on the View menu. A 1990s tutorial describes the same switch on the Edit menu: if that menu still offers Author, you are at Reader level. The command moved. The two levels are the idea that stayed.

At Reader level the authoring chrome is gone. What remains is the book. A person you give the book to also runs at Reader level. They need ToolBook, or the runtime that was licensed and packaged with the book. *COMPUTE!* in 1991 described Asymetrix's Author's Resource Kit as the license to ship that runtime. Later versions added a packager (the Wikipedia feature summary calls it AutoPackager) that wrapped a native lesson as a Windows installer. Packaging is a separate job from writing the page. It is described with the rest of delivery in [Publishing](../ecosystem/publishing.md).

## What changes when you switch

The objects do not change. The scripts do not change. What changes is which gestures are editing and which gestures are using.

At Author level, clicking a button selects it. At Reader level, clicking it sends `buttonClick`. At Author level, dragging a rectangle moves it. At Reader level, dragging is whatever the book defined, or nothing. This is why a script that "does nothing" is often a script that was never run: the author was still at Author level.

It is also why the product could be handed to a learner. The learner is not in a reduced copy of the authoring tool, hoping they do not hit a menu. They are at Reader level. The authoring menus are not the book.

## Testing without guessing

A practical loop, the one the example books in this guide use:

1. Stay at Author level while the script editor is open.
2. If the editor rejects the script, you are still at Author level. A quote left open, or an `end` that does not match the `to handle` line, is the usual cause.
3. Switch to Reader level and click the object whose handler you wrote.
4. Switch back before you try to move the object or edit the script.

The script editor reports a syntax error before the handler can run. A mistake in logic — the right page, the wrong field name — shows up only at Reader level, as a dialog from ToolBook or as a book that quietly does the wrong thing. Both are normal. The first is the language. The second is the book.

## Sources

- SumTotal Systems, *ToolBook 11.5 User Guide* (2012). The two levels, F3, the View menu, and what a user can do at Reader level.
- Kenyon College tutorial. The Edit-menu switch. <https://www.siddall.info/pew/toolbook.htm>
- University of Sofia, "Toolbook". Reader level runs scripts; Author level builds the book.
- *COMPUTE!*, May 1991. The Author's Resource Kit and the runtime license.
- Wikipedia, "ToolBook". AutoPackager in the feature summary. <https://en.wikipedia.org/wiki/ToolBook>
