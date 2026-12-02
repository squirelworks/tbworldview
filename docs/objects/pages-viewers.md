# Pages, backgrounds, books, viewers

These are objects even though you do not draw them with the rectangle tool. They have names, scripts, and properties, and they sit on the message path. The metaphor is in [The book metaphor](../design/metaphor.md). This page is the object-shaped detail from Dedmore's Instructor 2004 reference and the 11.5 user guide.

## Pages

A page has a `name`, a `pageNumber`, a script, and the objects on it. It does not have its own size. The background's size is the page's size.

Messages an author actually handles on a page: `enterPage` when the page is shown, `leavePage` when the reader is about to leave. The reference's warning on `leavePage` is easy to miss. Some bookkeeping the product does as a page closes happens because the message continues on its way. If your handler stops the message, that bookkeeping does not run. End a `leavePage` handler with `forward` unless you mean to swallow the leave. An example is in [Worked examples](../openscript/worked-examples.md).

`enterBackground` and `leaveBackground` are delivered to the current page. A handler with those names, placed in the page script, is in the right object. Placed only on the background, it is not where the reference says the message arrives.

## Backgrounds

The background holds the shared objects and the size. Its script is a good home for behavior every page on it should share, once you remember which messages actually arrive there and which arrive at the page and then get passed up. Navigation buttons that live on the background usually carry their own `buttonClick` handlers, so the background script stays empty. That is a normal book, not an unfinished one.

## Books

The book has a name, which in OpenScript is the path of the file (`name of this book` in that reference). It has a script, which is the right place for a handler that should see a message no page handled: a keystroke the page ignored, a function every page calls. It has `enterBook` and `leaveBook`.

A new book shows page 1 when it opens. The reference says the way to open on a different page is `defaultPage` of the main window, not a guess in `enterBook` that then navigates. Set the property if the front page is a cover and the real start is elsewhere. Either way works. The property is the one the product documented for the job.

## Viewers

A viewer is a window. The one already on screen is `mainWindow`. Others are windows you create to show another page beside it. They have a caption, a size, a `currentPage`, and a script. Dedmore's one-line close is `close this window`, on a button in the page the viewer is showing.

His reference says viewers are not part of a DHTML export. A native book can use them freely. A book that has to become a web lesson should keep its pop-up content on pages in the main window, or use whatever pop-up the later catalog offered for the web, rather than a viewer.

The 11.5 user guide's picture of a viewer is the glossary beside the lesson. That is still the best mental model: a second page, visible at the same time, closed when the reader is done.

## Sources

- Denny Dedmore, Instructor 2004 reference (2005). Page size, where background messages arrive, `forward` on `leavePage`, `name of this book`, `defaultPage`, `mainWindow`, `close this window`, viewers and DHTML.
- SumTotal Systems, *ToolBook 11.5 User Guide* (2012). Viewers in the basic-concepts chapter.
