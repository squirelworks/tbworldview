# Graphics

ToolBook was a drawing program as well as a scripting tool. *COMPUTE!* in 1991 spent as much time on the drawing tools — curves included — as on the language, and treated color as part of the pitch. An author who only needed a diagram could stay on the palette and never open a script.

Dedmore's Instructor 2004 reference sorts the graphic objects into three families: draw objects, paint objects, and picture objects. The names below are the ones that reference uses. A later version's palette may add a style; it did not, in the 11.5 user guide, stop calling these things objects with properties.

## Draw objects

A draw object is geometry. The reference names angled line, arc, curve, ellipse, irregular polygon, line, pie, polygon, rectangle, and rounded rectangle. They have fill and stroke (`fillColor`, `strokeColor`, and the `rgb` forms), a line style, a bounds, and a script. A rectangle can receive `buttonClick`. A diagram can be the button.

The Edit menu in that edition can convert one draw style into another. On a DHTML export, his note says draw objects are generally turned into pictures. The shape survives as an image. The live geometry does not.

Fill and stroke are the properties a script is most likely to touch: a mouse-over that changes `strokeColor`, a choice that fills a shape. Examples are in [Worked examples](../openscript/worked-examples.md).

## Paint objects

A paint object is a bitmap living on the page. The reference's warning is practical. Resizing a paint object crops it. It does not scale it. If the art is the wrong size, fix the art, or use a picture object and accept the other tradeoff below.

Paint objects can show a transparent color, in the manner of a GIF. The reference says to set `useChromakey` and to put the color that should disappear into `fillColor`. That is the property pair. The user interface for picking the color is the property sheet of the version you have.

## Picture objects

A picture object is the other way to place an image. The same reference says picture objects tend to paint more slowly than paint objects, and that the property sheet can convert a picture into a paint object when the speed matters and the cropping rule is acceptable. Both can be turned into a bitmap resource by pasting into a text field. That is his recipe for getting the bits into the book's resources. This guide has not re-tested it on 11.5.

## What a script can honestly do to a picture

Change whether it is `visible`. Move it by its position properties if the edition allows the object to move. Do not expect a one-line script to scale a paint object. The object model will crop, and the page will look clipped, and the script will have "worked".

For animation along a path, later ToolBook added path animation as a product feature (the Wikipedia feature summary names it). That is a property of the object in those versions, not a small loop an author has to write against the palette. The media chapter touches it.

## Sources

- *COMPUTE!*, May 1991. Drawing tools and color.
- Denny Dedmore, Instructor 2004 reference (2005). Draw-object kinds, paint versus picture, chromakey, cropping. <https://dennydedmore.com/toolbook/index.html>
- Wikipedia, "ToolBook". Path animation in the feature summary. <https://en.wikipedia.org/wiki/ToolBook>
