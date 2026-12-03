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

## How to use it

1. Download or clone this repository.
2. Open `index.html` in a web browser (Chrome, Safari, Firefox or Edge).
3. Click **Load PDF or image**, then **Load xlsx, xls or csv**, or click **Set up numbering**.
4. Click **Add field**, drag it into place and choose its content and style on the right.
5. Use the arrows at the top to step through the records.
6. Click **Save project** to keep the job as an `.apvd` file. Click **Open project** to pick it up again.

## Privacy

Your files never leave your computer: the PDF and spreadsheet are read inside your browser. An internet connection is needed only to load the app's fonts and its PDF and spreadsheet reading tools.

## Coming later

- Exporting finished pages as PDF, including several-up layouts with cut-and-stack ordering
