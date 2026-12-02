# HyperCard

HyperCard shipped from Apple on 11 August 1987. Bill Atkinson designed it. Dan Winkler began the language, HyperTalk. A stack is a file of cards. Cards share backgrounds. Objects on a card have scripts. A message that a script does not handle walks the hierarchy. Wikipedia's article is the history this page uses: bundled with new Macs, widely used for teaching, prototyping, and hypertext, last updated in 1998, withdrawn from sale in March 2004, never ported to Mac OS X as a native application.

ToolBook shipped from Asymetrix in May 1990 for Windows 3.0. *COMPUTE!* said it was inspired in part by HyperCard and HyperTalk, with a book where HyperCard has a stack. The family resemblance is real, and it is specific.

## The same shape

| Idea | HyperCard | ToolBook |
| --- | --- | --- |
| The file | A stack | A book (`.tbk`) |
| One screen | A card | A page |
| The shared layer | A background | A background |
| The language | HyperTalk | OpenScript |
| Where code lives | A script on an object | A script on an object |
| What runs the code | A handler for a message | A handler for a message |
| How you extend it | XCMD and XFCN resources | Calls to Windows DLLs, and system books |

Both were hypermedia tools from before the web, which means the links are inside the file, not URLs, unless a later version added URLs. Both let a person who would not write a Windows or Macintosh application still build one, badly or well. Atkinson described HyperCard as a software erector set. The Seattle Times in 1990 described ToolBook in the same spirit: a construction set that could record what you did.

Backgrounds are the deepest shared idea. In both products the background is a template that shows through every card or page that uses it, so a stack of records can share a form. ToolBook's record field, which exists on the background and stores different text on each page, is that idea made into an object type. HyperCard's fields on the background did the same job under HyperCard's rules.

## Where they are not the same product

Platform is the obvious one. HyperCard is a classic Mac OS program. ToolBook is a Windows program. A stack does not open in ToolBook, and a `.tbk` does not open in HyperCard.

Color and drawing arrived differently. ToolBook's 1991 review treats color and a real set of drawing tools, curves included, as part of the product you bought. HyperCard's own color story, in the Wikipedia article, is later and more awkward: color tools were licensed in around 2.2, and the article describes them as limited because the 2.0 base lacked internal color. Someone who chose ToolBook in 1991 for a color diagram was choosing a difference that existed, not a brochure line.

The working levels have different manners. ToolBook says Author and Reader out loud, and the switch is a command. HyperCard's authoring was in the same application, and for a while the free copy had authoring turned off, with a player sold separately after Claris took the product. The political story (free, then not free, then a player) is Apple's. ToolBook was commercial from the announcement *COMPUTE!* printed, with a separate runtime license if you wanted to ship your book.

Saving is a quieter difference. The HyperCard article describes the stack as storing object state immediately, so typing into a field writes the stack, and there is no separate database engine behind the cards. ToolBook is a document you edit at Author level and save. Dedmore's book notes include a compacting save. Treat the book as a file you save, not as a stack that has already saved each keystroke. **Unverified here:** this guide has not compared the two save models by running them. The HyperCard side is the Wikipedia account. The ToolBook side is the presence of an ordinary save, including the compacting save his reference describes.

The message order is the same kind of ladder and not the same rungs. HyperCard walks the card's hierarchy. ToolBook's 11.5 glossary walks graphic, page, background, book, system book, ToolBook. System books are the extra rung. They are how ToolBook shared a script across books without copying it into each one.

## What people built, on each side

HyperCard's published examples, from the Wikipedia article, include the original *Myst*, Voyager's Expanded Books, an early Whole Earth Catalog on CD-ROM, and a great many teaching stacks. ToolBook's published examples are in the [gallery](../gallery/). They lean toward training and reference, which is where Asymetrix took the company, not toward graphic adventures. That is a tendency in the sources this guide found. It is not a rule of the object model. The object model would have allowed a game. The company, and the customers who wrote papers about it, built lessons.

## Sources

- Wikipedia, "HyperCard". Dates, Atkinson, Winkler, the stack, backgrounds, HyperTalk, XCMDs, color, the player, *Myst* and the other titles. <https://en.wikipedia.org/wiki/HyperCard>
- *COMPUTE!*, May 1991. The HyperCard comparison, color, drawing tools, the runtime kit. <https://www.atarimagazines.com/compute/issue129/71_Toolbook_proves_obje.php>
- *The Seattle Times*, 22 May 1990. ToolBook as a construction set.
- SumTotal Systems, *ToolBook 11.5 User Guide* (2012). Object hierarchy.
- Denny Dedmore, Instructor 2004 reference. Compacting save, system books.
- University of Sofia, "Toolbook". Extending OpenScript with DLLs.
