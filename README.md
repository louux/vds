# Variable Data Studio

A web app for making variable-data print layouts: name badges, mailers, addressed postcards, numbered tickets and more.

Load your artwork, connect a spreadsheet (or set up numbering), place text fields on the artwork and step through every record to check it.

## Features

- **Artwork:** PDF (all pages) or an image as the background.
- **Data:** load a spreadsheet (xlsx, xls, csv), or create a numbered sequence for tickets:
  - start, end and count by
  - count backwards
  - leading zeros
  - text before and after
  - check digits (MOD 7, MOD 9, MOD 10 Luhn, MOD 11)
- **Text fields:** place, move and resize. Link each field to a column, the number or fixed text. Set the font, size, color, bold, italic and alignment.
- **Length check:** see the shortest and longest entry in a column and jump straight to it.
- **Shrink to fit:** optionally keep long text on one line by shrinking it to fit the field.
- **PDF check:** a drawer that lists the CMYK values, RGB and spot colors, and transparency used, plus the media, crop, bleed, trim and art boxes in inches.
- **Preview:** step through records, switch PDF pages and zoom.
- **Projects:** save a whole job as one `.apvd` file (artwork, data or numbering settings, and all fields) and open it again later. Cmd+S (Ctrl+S on Windows) saves.
- **Export PDF:** one PDF with every record, each the same size as the artwork. With a multi-page PDF, every record gets all the pages (for example front and back). The artwork stays sharp and keeps its colors and page boxes (trim, bleed). Text matches the preview, its fonts are embedded, and its color is saved as CMYK (black prints as 100% black). Jobs of hundreds of thousands of pages work, with a progress bar and a Cancel button.
- **Fonts:** Archivo, Playfair Display, Bebas Neue, Oswald, Courier Prime, Caveat, plus Georgia, Arial and Times New Roman. For those last three the app uses free look-alikes with the same letter widths (Gelasio, Arimo, Tinos), both on screen and in the PDF, because the originals can't be embedded freely.
- **Google Fonts:** the 10 most used sans serifs: Roboto, Open Sans, Montserrat, Inter, Poppins, Lato, Roboto Condensed, Raleway, Noto Sans and Nunito Sans (English and Western European letters). All fonts are free to use commercially.
- **Your own fonts:** select a field and click **Load font file** to use your own .ttf, .otf or .woff font. Pick the Regular, Bold and Italic files together and they become one font. Fonts stay on your computer and aren't saved in the project, so load them again after opening a project. Fonts whose licence doesn't allow putting them in a PDF are refused.
- **Missing letter check:** before saving, the export warns if a font doesn't have a letter your data uses (for example Polish Ł), so nothing prints blank.

## How to use it

1. Download or clone this repository.
2. Open `index.html` in a web browser (Chrome, Safari, Firefox or Edge).
3. Click **Load PDF or image**, then **Load xlsx, xls or csv**, or click **Set up numbering**.
4. Click **Add field**, drag it into place and choose its content and style on the right.
5. Use the arrows at the top to step through the records.
6. Click **Save project** to keep the job as an `.apvd` file. Click **Open project** to pick it up again.
7. Click **Export PDF** (bottom of the left panel) to make the finished PDF.

## Privacy

Your files never leave your computer: the PDF and spreadsheet are read, and the finished PDF is made, inside your browser. An internet connection is needed only to load the app's fonts and its PDF and spreadsheet tools.

## Coming later

- Several records per sheet (N-up) with cut-and-stack ordering
