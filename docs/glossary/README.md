# Glossary

Short definitions for the words this guide uses. The chapter folders expand them. Product limits that changed between versions are left in the cited references, not copied here as numbers.

**Actions Editor.** The smaller language added in ToolBook 7.1. A sequence written in it can run in a native book and in a DHTML export. OpenScript stays in the native engine.

**Author level.** The working level where you create and edit objects, properties, and scripts.

**AutoPackager.** The later tool that wrapped a native lesson as a Windows installer. The 1991 equivalent, in *COMPUTE!*, was a runtime license called the Author's Resource Kit.

**Background.** The shared layer behind one or more pages. It has the size. Objects on it appear on every page that uses it. Record fields live here.

**Book.** The ToolBook file. A native book is a `.tbk`. An application can be several books linked together.

**Button.** An object the reader clicks. Push buttons, radio buttons, and check boxes are styles of that object, not separate languages.

**Catalog.** The store of ready-made objects in later versions: buttons, shapes, navigation, media players, question layouts. What it shows depends on whether the book is aimed at native delivery or DHTML.

**Combo box.** A list the reader picks from, with an optional box to type in. Its own object type in the Instructor 2004 reference.

**DHTML export.** A web publish of a book. OpenScript handlers are not what runs. Actions Editor sequences are.

**Draw object.** Geometry: line, arc, curve, ellipse, pie, polygon, rectangle, and the related styles named in the Instructor 2004 reference. Fill, stroke, and a script.

**Field.** An object that holds text. `text` is the characters. `activated` chooses between typing and clicking.

**Handler.** The OpenScript that answers one message. It starts with `to handle` and the message name.

**Hotword.** A span of text inside a field that behaves as a button. Its parent is the field.

**Instructor.** The ToolBook II edition with full OpenScript, sold beside Assistant. The product name dropped the word at 9.5, on the Wikipedia version list.

**Assistant.** The edition aimed at authors who wanted templates more than a language. The Wikipedia version list calls 9.01 the last one.

**Message.** What ToolBook sends when something happens. `buttonClick` is the click. `enterPage` is the page being shown.

**Native book.** A book that runs in ToolBook or the ToolBook runtime on Windows.

**Neuron.** The plug-in and ActiveX control that played a native `.tbk` inside a browser of that era, OpenScript included. Retired in ToolBook 11, on the Wikipedia version list.

**Object.** A button, field, graphic, hotword, group, page, background, viewer, or book. Objects have properties and can have scripts.

**OpenScript.** ToolBook's scripting language for native books.

**Page.** One screen. It does not have its own size; the background does. It has a name, a number, and a script.

**Paint object.** A bitmap on the page. In the Instructor 2004 reference, resizing it crops rather than scales.

**Picture object.** The other image object. The same reference describes it as slower to paint, and convertible to a paint object.

**Property.** A named value of an object, such as `text` of a field or `visible` of a shape.

**Reader level.** The working level where the book runs, and where you test it.

**Record field.** A field that exists on the background and stores different text on each page that shares that background.

**Runtime.** The player you could license and ship so a reader did not need the authoring tool.

**Script.** The OpenScript attached to one object. A set of handlers.

**Stage.** The object a media clip plays in. In Dedmore's reference the media paints above other objects on the page.

**System book.** A book whose script is shared with other books. Published sources use the extension `.sbk`.

**Viewer.** A window other than the main window, showing a page. The main window is the viewer `mainWindow`. Viewers do not export to DHTML, in the Instructor 2004 reference.
