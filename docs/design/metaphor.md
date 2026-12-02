# The book metaphor

A ToolBook application is one or more books. Each book is a file. The native extension, used throughout the 11.5 user guide and in published course notes from the 1990s, is `.tbk`.

Inside the book, order is the order of the pages. You can also ignore that order. A button or a hotword can jump to a named page, to a page in another book, or out to a web address in the versions that learned to do that. A glossary book beside a lesson book is a normal arrangement: two files, linked, rather than one file that contains everything.

## Pages and backgrounds

A page is one screen. It is also an object, so it can have a name, a script, and properties.

A background is the layer behind the page. Several pages can share one background, and one book can hold many backgrounds. Anything you put on the background — a band of navigation buttons, a title rule, a record field — appears on every page that uses that background, in the same place. Change it once and every one of those pages changes. The 11.5 user guide makes the storage point explicit: ToolBook keeps one copy of the background and of the objects on it.

Denny Dedmore's Instructor 2004 reference adds a detail that surprises people who think of a page as a sheet of paper with its own dimensions. In that reference, the background has the size. The page does not. A background size of nothing in particular means "use the book's size". The page is the foreground layer on top of that shared sheet.

In ToolBook 11.5, Insert → New Page adds a page that keeps the current background. Insert → New Background starts a page whose background is new, so later edits to it do not leak into the pages you already laid out. A 1990s campus tutorial puts the same two commands on the Object menu. The idea is stable. The menu title moved.

There is a second surprise in the same reference. The messages `enterBackground` and `leaveBackground` are delivered to the current page, not to the background object whose name they carry. A handler for them belongs on the page (or somewhere the page will pass the message), even though the words say background. The message walk itself is described in [Handlers and messages](../openscript/handlers-and-messages.md).

## What a background is good for

The training books people actually shipped used the background as the chrome: next, back, a title, sometimes a score. The page held the picture and the paragraph that changed. That split is the practical reason the metaphor exists. It is also the database trick. A record field lives on the background, and each page that shares the background holds its own text for that field. The form stays. The record changes. *COMPUTE!* in 1991 already called record fields out as ToolBook's support for building a database. Dedmore's reference is where the rule is stated for a later edition: a record field exists on the background, and when you want its text from OpenScript you talk about it as if it were on the page.

## Viewers

The main window shows one page. A viewer is another window that shows a page at the same time: a definition, a help card, a palette you wrote yourself. The 11.5 user guide introduces viewers in the basic-concepts chapter. Dedmore's reference says the window you are already looking at is the viewer named `mainWindow`, and that a viewer does not survive a DHTML export. A small pop-up is still the right tool in a native book. It is the wrong tool if the book has to become a web page.

## System books

A system book is a book whose script is available to other books. You put the handlers you want everywhere — a navigation habit, a function several lessons call — in the system book, and the books you author can see them. Dedmore's 2004 reference talks about binding system books from the File menu, and names reader and hyperlink system books that shipped with that Instructor release, using the extension `.sbk`. A 1999 conference paper from Moscow State University describes the same extension for system books the authors wrote themselves. The extension is published. The set of system books that shipped changed with the version, so this guide does not try to list them.

A system book is still a book. It is not a separate kind of program, and it is not a DLL. Calling a Windows DLL from OpenScript was a different extension, described in the Sofia course notes as something an experienced author could add. The [ecosystem](../ecosystem/) chapter separates those.

## How the pieces sit together

```
book  (.tbk)
  background
    objects that every page on this background shares
    record fields (the form)
  page
    objects that belong to this page only
    the text of those record fields, for this page
  viewer
    some other page, in another window
system book
  handlers offered to the books that use it
```

None of that requires a script. You can make a short book of pages, put the navigation on the background, and use the linking tools for buttons and hotwords. The Sofia notes mention a script recorder that writes OpenScript from actions you perform, and an AutoScript list of ready-made handlers (playing a sound, a visual transition). Script is how the book stops being a stack of slides.

## Sources

- SumTotal Systems, *ToolBook 11.5 User Guide* (2012). Books, pages, backgrounds, viewers, Insert → New Page, Insert → New Background.
- Kenyon College, "Learning Technologies Multimedia Toolbox". Object | New Page and Object | New Background. <https://www.siddall.info/pew/toolbook.htm>
- University of Sofia, "Toolbook". Books as files, hotwords, the script recorder, AutoScript, DLLs. <https://www-it.fmi.uni-sofia.bg/courses/maten/module3/toolbook.html>
- *COMPUTE!*, May 1991. Record fields and the book metaphor.
- Denny Dedmore, *OpenScript & Actions Editor Programming Reference Guide*, ToolBook Instructor 2004, third edition, August 2005. Background size, where background messages are delivered, record fields, `mainWindow`, system books, viewers and DHTML. PDF linked from <https://dennydedmore.com/toolbook/index.html>.
- D. A. Esikov and R. A. Turevskaya, "Multimedia Information System on Child Clinical Psychology". System books and the `.sbk` extension in a published ToolBook project. <http://toolbook-esdmm-c.1gb.ru/Download/Toolbook/eden_psy.pdf>
