# A short hypertext

Three pages that link by words in the text, not by a Next button. This is the use *COMPUTE!* and the Sofia notes describe for a hotword: a word that behaves as a button, so a page can point at another page the way a reference book points at an entry.

The pages are original. They are not a summary of anyone's course.

## Pages

Name the pages. The name property, not the sentence in the field.

- Page `harbor` — field text: `The harbor keeps the boats. The market is up the hill. The light is on the point.`
- Page `market` — field text: `The market sells fish from the harbor and oil for the light.`
- Page `light` — field text: `The light stands on the point, above the harbor.`

Create `harbor` first, then add pages. If Insert → New Page gives each one the same background, put a small Back-style button on the background only if you want it. This exercise is about the words. A single button on the background that does `go to page "harbor"` is a reasonable way home. Its caption can be `Harbor`.

## Hotwords

At Author level, on `harbor`, select the word `market` inside the field and make it a hotword. The command sits with the text tools; the 11.5 user guide treats this as a hyperlink, and the Sofia notes call it a hotword with a script. Use a script so the target is obvious:

```
to handle buttonClick
    go to page "market"
end buttonClick
```

Select `light` in the same field. Second hotword, second handler, `go to page "light"`.

On `market`, make `harbor` and `light` hotwords the same way. On `light`, make `harbor` a hotword back.

## Run

Reader level, on `harbor`. Click `market`. You should be on the market page, and the word you clicked was the button. Click `light`, then `harbor`. If a click edits the field instead of following the word, the field is still in the state where the reader types. Dedmore's reference uses `activated`: set it true when a click should hit hotwords rather than place a caret. Do that on each field before you judge the links.

## What to notice

The pages have no order that matters. `go to page "market"` does not care that the market page is page 2. Reorder the pages at Author level and the words still work. The Next button in the tour book will not survive a reorder with its meaning intact, because "next" means "the following page in the book", not "the page I had in mind".

Hypertext in ToolBook is that difference. The book is a set of named pages. The links are handlers. The background, if you add one, is only the furniture.
