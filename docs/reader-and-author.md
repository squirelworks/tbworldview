# Reader and Author

ToolBook has two working levels.

Author level is where you build the book: create and change objects, set properties, and write scripts. A new session starts here.

Reader level is where the book runs. Navigation, field entry, and scripts behave as they will for someone using the book. You also use Reader level to test while you are still writing.

In ToolBook 11.5 you switch with F3, or with Author or Reader on the View menu. A 1990s tutorial describes the same switch on the Edit menu: if that menu shows Author, you are at Reader level, and choosing it moves you to Author.

At Reader level the authoring palettes are out of the way. Clicking a button sends a message. If that button has a handler for the message, the handler runs. See [OpenScript](openscript.md).

A book you give to someone else runs at Reader level. They need ToolBook, or the runtime that was packaged with the book.

## Sources

- SumTotal Systems, *ToolBook 11.5 User Guide* (2012). Author level, Reader level, and the F3 / View menu switch.
- Kenyon College tutorial, for the Edit-menu switch in an earlier version. <https://www.siddall.info/pew/toolbook.htm>
- University of Sofia, "Toolbook". Reader level runs scripts; Author level builds the book.
- *COMPUTE!*, May 1991. Distributing a book to people who do not own ToolBook required a runtime license (the Author's Resource Kit, in that year's product). Later versions shipped a packager for native installers; the Wikipedia feature summary names it AutoPackager.
