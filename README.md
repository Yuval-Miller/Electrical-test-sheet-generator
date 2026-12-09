# Electrical Test Sheet Generator

A browser-based tool that generates printable A4 test sheets for manual continuity testing of wire harnesses, with a defined place for every result.

**Live demo:** https://yuval-miller.github.io/Electrical-test-sheet-generator/

![Screenshot of the generator](docs/screenshot.png)

## The problem

During manual continuity testing of wire harnesses with a Fluke meter, assemblers recorded results on a paper sheet. That sheet was disorganized and had no clear place for results. A harness can have several connectors, each with anywhere from 1 to 30 pins to test. Because there was no defined place for each result, results were often written unclearly or left out, and the quality manager raised this as a problem.

## The solution

The user enters the harness connectors and their pin counts in a table. The tool produces exactly the number of printable A4 pages needed, with a defined cell for every test and every unit. The sheets can also be filled on a computer and exported to Excel, so nothing has to be written by hand.

**Who it is for:** assemblers and quality staff who perform and record manual continuity tests on wire harnesses.

**Status:** finished and in regular use at the author's workplace.

## Features

- **Connector table:** enter connector names and pin counts. The number of tests is calculated automatically from the total pins and can be changed manually.
- **Exact page count:** the tool calculates and shows how many pages will be produced before you create them.
- **Part A: test list** (A4 portrait, 20 tests per page): test number, source and target for every test.
- **Part B: results per unit** (A4 landscape, 10 tests × 20 units per page): unit number, S/N, a resistance cell (Ω) for every test, MEGGER (MΩ) and Pass / Fail.
- **Header fields** on every page: date, drawing number and tester name, plus page number and total pages.
- **Two creation modes:**
  - **Print blank:** empty tables, ready to print or fill on screen.
  - **Fill with help:** the "Source" column is filled automatically from the connectors in the format `connector.pin` (for example `P10.2`).
- **On-screen editing before printing:**
  - Click a cell to type; Tab / Enter move between cells.
  - Drag a cell (or a selection) to swap its content with another cell in the same column.
  - Ctrl + click / drag to select cells; Ctrl + A selects all cells on a page.
  - Ctrl + C / Ctrl + V to copy and paste; Backspace clears a cell or selection.
  - Double-click the date, tester or notes fields to edit them.
- **Serial-number sequence:** type a number in an S/N cell and fill the following units automatically.
- **Fill column:** type a value in a result, MEGGER or Pass / Fail cell and copy it to all following units.
- **Excel export:** download all sheets, including anything typed on screen, as an Excel file with one worksheet per page.
- **Print:** print-ready layout with the on-screen controls hidden.

## How to use

1. Open the [live demo](https://yuval-miller.github.io/Electrical-test-sheet-generator/), or download `index.html` and open it in a browser.
2. Choose a language.
3. Optionally enter the drawing number.
4. Enter each connector's name and number of pins. Press Enter to add a new connector row. The number of tests fills in automatically.
   If you do not enter connectors, type the number of tests yourself.
5. Enter how many units of the same harness are being produced.
6. Click **Create test sheets** and choose **Print blank** or **Fill with help**.
7. Optionally edit the sheets on screen.
8. Click **Print**, or **Fill on computer (Excel)** to download an Excel file.

### Page count

- Part A pages = tests ÷ 20, rounded up.
- Part B pages = (tests ÷ 10, rounded up) × (units ÷ 20, rounded up).

Example: 45 tests and 30 units → 3 Part A pages + 5 × 2 = 10 Part B pages = 13 pages.

## Languages

The user interface is available in **Hebrew**, **English** and **Russian**.

## Limits

- Maximum **300 tests** and **300 units** per run.
- The printed sheets and the Excel file are always in **Hebrew** (right-to-left), whatever the interface language.
- **Fill with help** needs at least one connector with pins, and every connector with pins must have a name.
- Nothing is saved. Refreshing the page or going back to the form erases what was typed on the sheets. Export to Excel to keep a copy.
- The Excel file uses the XML Spreadsheet 2003 format with an `.xls` extension. Excel may show a format warning when opening it.
- Designed for desktop use with a mouse and keyboard. In regular use with Microsoft Edge.

## Technical notes

- A single HTML file (`index.html`) with inline CSS and plain JavaScript.
- No dependencies, no build step, no server.
- Runs entirely in the browser. No data is sent anywhere.

## Built with AI assistance

This tool was built with AI assistance.

## License

[MIT](LICENSE)
