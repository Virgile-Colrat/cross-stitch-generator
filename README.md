# Two-colour cross-stitch generator

## How it works

* Splits the text at a word boundary nearest to half the total character count.
* Renders parts either left, center or right justified 
* Uses red for the first part, cyan for the second, and purple for stitches occupied by both.
* PNG export is generated in the browser. PDF export uses jsPDF from a CDN and therefore needs an internet connection when exporting.

The app is static: it does not upload the text or generated pattern to a server.

