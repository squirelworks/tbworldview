# Publishing

A book has to leave the author's machine. ToolBook accumulated several ways to do that, and they do not run the same script.

## Native book and runtime

The file is a `.tbk`. It opens in ToolBook, or in the runtime that was packaged with it. *COMPUTE!* in 1991 is explicit that distributing a book meant licensing the runtime (the Author's Resource Kit that year). Later, the Wikipedia feature summary names AutoPackager as the tool that wrapped a native lesson in a Windows installer. The reader installs something, then runs the book at Reader level. OpenScript runs.

System books the lesson depends on have to be present. Dedmore's reference tells the author to bind them so a runtime build includes the ones the scripts call. A book that works on the author's machine and fails on a clean runtime install is often a system book that was never bound. That is a packaging fact from his reference, not a defect in the page.

## Neuron

Neuron is the way a native book was played in a browser without being turned into HTML. The Sofia course notes, describing the ToolBook II era, call it a Netscape plug-in and an ActiveX control. With it, Internet Explorer or Netscape could run a `.tbk` and keep the native feature set, including OpenScript. The catalog guide Dedmore wrote for 8.5 treats "native, including Neuron" as one deployment, distinct from DHTML.

Wikipedia's version list says Neuron was added during the 6.x years and retired in ToolBook 11, when it was removed from the product. **Unverified here:** that schedule is the Wikipedia report of SumTotal's list, which this guide did not re-check against the archive. Dedmore's knowledge base still indexes Neuron among the downloads he kept. A book from the Neuron years needs that add-on, and a browser of that era, if you are trying to see it the way it was delivered. Opening the `.tbk` in ToolBook itself does not need Neuron.

## DHTML

ToolBook 7.1 added a DHTML export and the Actions Editor, according to the same version list. The export is a set of browser files. OpenScript handlers are not part of what runs. Actions Editor sequences are. Dedmore's reference, written for the 2004 product, is full of the consequences: draw objects generally become images, a combo box will not grow its list after export, a viewer does not export, some catalog objects exist only for one target.

If you have a pile of HTML next to a `.tbk`, you have the web export, or you have someone's later conversion. The HTML will not run `to handle buttonClick`. The `.tbk` will, in a native ToolBook.

## Other outputs the later product advertised

Wikipedia's feature summary also names SCORM and AICC support in web-published lessons, so a lesson could be dropped into a learning-management system that spoke those standards, and a PowerPoint converter (SumTotal Publish to ToolBook) that built a book from a presentation. Both are delivery and import features of the late product. They are not how a 1994 Multimedia ToolBook title was shipped. A CD-ROM with a runtime and a `.tbk` was the earlier pattern, and it is the pattern the Purdue and Monash papers in the [gallery](../gallery/) are describing.

## Sources

- *COMPUTE!*, May 1991. Runtime licensing.
- Wikipedia, "ToolBook". AutoPackager, Neuron's place on the version list, DHTML and the Actions Editor at 7.1, SCORM, the PowerPoint converter. <https://en.wikipedia.org/wiki/ToolBook>
- University of Sofia, "Toolbook". Neuron as a plug-in and ActiveX control. <https://www-it.fmi.uni-sofia.bg/courses/maten/module3/toolbook.html>
- Denny Dedmore, catalog guide (2003) and Instructor 2004 reference (2005). Native versus DHTML, bound system books, what does not survive export. <https://dennydedmore.com/toolbook/index.html>
