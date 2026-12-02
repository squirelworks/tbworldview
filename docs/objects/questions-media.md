# Questions, media, and the Catalog

The objects in the previous pages are the palette. From the mid-1990s the product also shipped a Catalog: a store of objects you drag on, many of them already scripted. Dedmore's *ToolBook Catalog Objects Fully Explained* (February 2003, for ToolBook 8.5) is a tour of that store for one edition. The Wikipedia feature summary for the later product describes the same idea and adds what the training line became famous for: question objects, media players, path animation, and simulation tools.

This page is that layer. It is not a second object model. A catalog button is still a button, or a group of objects with a script already written.

## What the 8.5 catalog contained

Dedmore's catalog book organizes objects by job. The categories in its contents include buttons with no behavior of their own (push buttons, check boxes, radio buttons, labels), draw objects (the geometry already covered, plus a few regular polygons), clip art and backdrops, media players, navigation panels and hotwords, pages, placeholder objects aimed at the web, and a large set of question layouts: multiple choice, true/false, matching, ordering, fill-in, drag-and-drop.

His introduction makes a distinction worth keeping. The catalog shows the objects that match the book's deployment. Some objects are for a native book (including Neuron, the browser add-on that played native books). Some are for a DHTML export. Some work in both. Switching the book's target hides the ones that do not belong. If a widget is missing, the book may be aimed at the other target.

The question layouts are pre-built interactions: the text of the question, the choices, and the scoring behavior, arranged so an author can drop them in. The Wikipedia summary names the same family for the later product (true/false, multiple choice, matching, and scoring such as "score this page") and says the Actions Editor can branch on those scores. OpenScript can too, in a native book. A from-scratch question, with no catalog object, is the checklist in [Example books](../examples/checklist.md). It is deliberately smaller than a catalog question. It shows the mechanism.

## Media

The 8.5 catalog lists players for the media engines of that era: a universal player, Flash, video, streaming players, and a stage. Dedmore's programming reference treats the stage as an object. Media played in a stage paints above other ToolBook objects, even if those objects overlap the stage on the page. Transitions can be set on the stage (`preEffect`, `postEffect` in that reference). A stage that is hidden can still play, and the media shows while it plays. That is his account. Plan the page so the stage has a place to be visible, rather than discovering the overlap at Reader level.

Wikipedia's feature list for the mature product names four media technologies the universal player drew on: Windows Media, RealPlayer, QuickTime, and Flash. Which of those a given version actually embedded changed with the year. The 9.0 line, on the Wikipedia version list, moved the universal player from an older media-player baseline to a later one. Treat "it plays video" as true for the product, and treat a missing codec as a problem for the version and the machine, not as a script bug.

Path animation, in the same feature summary, is the later way to move any object along a path without writing the motion as a loop. It is configuration on the object. A script can still show and hide, or move, when the path tool is the wrong shape for the job.

## Questions are optional

A book does not need a question object to be a ToolBook book. The 1990 product was a construction set. Training widgets arrived because that is where the company took the product, not because a page is unfinished without a score. If you are reading an old `.tbk` and it has no questions, it may be a catalog, a kiosk, or a document. Those were normal books.

## Sources

- Denny Dedmore, *ToolBook Catalog Objects Fully Explained*, ToolBook 8.5, February 2003. Categories, deployment filtering, question layouts, players. <https://dennydedmore.com/toolbook/index.html>
- Denny Dedmore, Instructor 2004 programming reference (2005). The stage object.
- Wikipedia, "ToolBook". Catalog, question objects, media technologies, path animation, scoring. <https://en.wikipedia.org/wiki/ToolBook>
