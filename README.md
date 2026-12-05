# Variable Data Studio

A web app for making variable-data print layouts: name badges, mailers, addressed postcards, numbered tickets and more.

Load your artwork, connect a spreadsheet (or set up numbering), place text fields on the artwork and step through every record to check it. The left side guides you through four steps (Artwork, Data, Text fields, Export) and only shows the options you need at each step.

## Features

- **Artwork:** PDF (all pages) or an image as the background.
- **Data:** load a spreadsheet (xlsx, xls, csv), or create a numbered sequence for tickets. Add a second number (Number 2) with its own settings if a ticket needs two different numbers. Each number has:
  - start, end and count by
  - count backwards
  - leading zeros
  - text before and after
  - check digits (MOD 7, MOD 9, MOD 10 Luhn, MOD 11)
- **Text fields:** place, move and resize. Link each field to a column, the number or fixed text. Set the font, size, CMYK colour (type exact C, M, Y and K percentages), bold, italic and alignment.
- **Rotation:** turn a field a quarter turn at a time with the ↺ and ↻ buttons, or type any angle in degrees (counter-clockwise, like Illustrator). A field turns around the middle of its first line, so a one-line field stays in place. Turned fields still move, resize along their text, snap and shrink to fit, and the PDF matches the preview.
- **White box behind text:** tick it in a field's settings to put a white box behind the text, for example when a numbered job has no white space for the number. The box is as wide as the field and as tall as the text, plus a margin you choose. In the PDF it's paper white (no ink) and covers the artwork underneath.
- **Rulers and guides:** rulers in inches along the top and left of the artwork, counting from the trim corner (or the page corner if the PDF has no trim box). Drag from a ruler to add a guide, drag a guide back onto a ruler to remove it, and double-click a guide to type its exact position. Hold Shift while dragging a guide to stick to 1/16 inch. Guides are saved in the project.
- **Snapping:** a field you move snaps its left, centre or right and its top, middle, bottom or baseline to guides, to the artwork's edges and centre, and to the other fields. Hold Cmd (Ctrl on Windows) to move without snapping. Arrow keys nudge the selected field by 1 pt (10 pt with Shift).
- **Length check:** see the shortest and longest entry in a column and jump straight to it.
- **Shrink to fit:** optionally keep long text on one line by shrinking it to fit the field.
- **PDF check:** a button under the artwork that opens a list of the CMYK values, RGB and spot colors, and transparency used, plus the media, crop, bleed, trim and art boxes in inches.
- **Preview:** step through records, switch PDF pages and zoom.
- **Projects:** save a whole job as one `.apvd` file (artwork, data or numbering settings, and all fields) and open it again later. Cmd+S (Ctrl+S on Windows) saves.
- **Export PDF:** one PDF with every record, each the same size as the artwork. With a multi-page PDF, every record gets all the pages (for example front and back). The artwork stays sharp and keeps its colors and page boxes (trim, bleed). Text matches the preview and is converted to outlines (vector shapes), so the PDF contains no fonts and nothing can reflow or be substituted at the printer. Text uses exactly the CMYK values you set. Jobs of hundreds of thousands of pages work, with a progress bar and a Cancel button. Each letter shape is stored once and reused, which keeps files small; Illustrator shows each reused letter as a clipping group. Tick **Plain shapes (for editing in Illustrator)** in step 4 to get plain shapes with no clipping groups instead, at the cost of a much bigger file (about 15 times bigger in a test). The choice is saved in the project.
- **Fonts:** Archivo, Playfair Display, Bebas Neue, Oswald, Courier Prime, Caveat, plus Georgia, Arial and Times New Roman. For those last three the app uses free look-alikes with the same letter widths (Gelasio, Arimo, Tinos), both on screen and in the PDF, because the originals can't be used freely.
- **Google Fonts:** the 10 most used sans serifs: Roboto, Open Sans, Montserrat, Inter, Poppins, Lato, Roboto Condensed, Raleway, Noto Sans and Nunito Sans (English and Western European letters). All fonts are free to use commercially.
- **Your own fonts:** select a field, open **More options** and click **Load font file** to use your own .ttf, .otf or .woff font. Pick the Regular, Bold and Italic files together and they become one font. Fonts stay on your computer and aren't saved in the project, so load them again after opening a project. Fonts whose licence doesn't allow putting them in a PDF are refused.
- **Colour themes:** five small squares next to the title switch the app's colours: Atom One Light (the default), One Dark, Solarized Light, Nord and Classic. Hover over a square to see its name. Your choice is remembered in your browser.
- **Missing letter check:** before saving, the export warns if a font doesn't have a letter your data uses (for example Polish Ł), so nothing prints blank.

## How to use it

1. Download or clone this repository.
2. Open `index.html` in a web browser (Chrome, Safari, Firefox or Edge).
3. Step 1, **Artwork:** click **Load PDF or image**.
4. Step 2, **Data:** click **Spreadsheet** to load an xlsx, xls or csv file, or **Numbering** for numbered tickets. For a second, separate number, click **+ Add a second number**.
5. Step 3, **Text fields:** click **Add text field** and drag it into place. Each new field appears under the last one. Switching between a spreadsheet and numbering deletes the fields linked to the old data (you're asked first). Its settings open on the right: what it shows, font, size, colour, style and rotation. Less-used settings are under **More options**. Press Esc or × to close them.
6. Drag guides out of the rulers to line fields up; fields snap to them. Use the bar under the artwork to step through the records, switch PDF pages, zoom and open the **PDF check**.
7. Click **Save project** (top right) to keep the job as an `.apvd` file. Click **Open project** to pick it up again.
8. Step 4: click **Export PDF** (top right) to make the finished PDF.

## How it's built

Variable Data Studio is a single web page, `index.html`, written in plain HTML, CSS and JavaScript. There's nothing to install, no build step, no server and no database: open the file in a browser and everything runs right there on your computer.

It stands on a few excellent free, open-source tools, loaded from public CDNs when the page opens:

| Tool | What it does here | Licence |
|---|---|---|
| [PDF.js](https://mozilla.github.io/pdf.js/) by Mozilla | Shows your PDF artwork on screen | Apache 2.0 |
| [pdf-lib](https://pdf-lib.js.org/) | Builds the exported PDF and reads the details for the PDF check | MIT |
| [fontkit](https://github.com/Hopding/fontkit) | Reads font files for letter shapes and spacing, so text can be turned into outlines | MIT |
| [SheetJS](https://sheetjs.com/) Community Edition | Reads xlsx, xls and csv spreadsheets | Apache 2.0 |
| [Fontsource](https://fontsource.org/) | Supplies the built-in fonts (Google Fonts and others) | Each font's own open licence, mostly the SIL Open Font License |

## Privacy

Your files never leave your computer: the PDF and spreadsheet are read, and the finished PDF is made, inside your browser. An internet connection is needed only to load the app's fonts and its PDF and spreadsheet tools.

## Coming later

- Several records per sheet (N-up) with cut-and-stack ordering
