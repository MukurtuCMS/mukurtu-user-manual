---
tags:
    - roundtrip
---

# File Formats and Spreadsheet Tools

!!! Roles "User roles" 
    Administrator, Mukurtu manager, Roundtrip manager

The Roundtrip tools use CSV, Excel (.xlsx), and OpenDocument (.ods) spreadsheets for import and export. CSV is our default recommended format. Older Excel files (.xls) aren't supported: save them as .xlsx or CSV first. Here are some things to keep in mind when working with spreadsheets.

## File formats and character encoding:

- Spreadsheets can use CSV (comma-separated values), Excel (.xlsx), or OpenDocument (.ods) format.
    - CSV is a non-proprietary spreadsheet format that can be opened by all spreadsheet tools. 
    - While it does not support things like cell highlighting and text styling, it is reliable, portable, and accessible.
- CSV spreadsheets must use Unicode UTF-8 character encoding.
    - UTF-8 is the most commonly used character encoding system used online.
    - Most non-English keyboards are developed to use UTF-8 encoding to ensure that their characters are accurately and reliably displayed across operating systems and web browsers.
- Exports will generate ZIP archives for download.
    - ZIP archives compress files and folder directories to reduce their size and facilitate transfer of larger files.
    - All operating systems have built-in tools to create and open ZIP archives. They are often found under “compress” actions.
        - [Zip and unzip files (Windows)](https://support.microsoft.com/en-us/windows/zip-and-unzip-files-8d28fa72-f2f9-712f-67df-f80cf89fd4e5)
        - [Compress or uncompress files and folders on Mac](https://support.apple.com/en-ca/guide/mac-help/mchlp2528/mac)

## Excel and OpenDocument workbooks

When you select "Next" on the import upload page, Mukurtu converts each workbook into CSV files:

- Each visible sheet with a header row becomes its own file, named after the workbook and the sheet (for example, `Items - Words.csv`). A workbook with one sheet keeps the workbook's name.
- Hidden sheets and sheets with no header row are skipped.
- Formulas import their last calculated value. Dates import as `YYYY-MM-DD`, or `YYYY-MM-DDTHH:MM:SS` if they include a time. Cells with errors import as blank.
- A workbook can have up to 100 sheets and 50,000 rows in total. Split larger workbooks into smaller files.
- Leave the CSV delimiter, enclosure, and escape character settings at their defaults when you import a workbook.

When you export, choose the file format on the export page. An Excel or OpenDocument export contains one workbook with a sheet for each type, instead of a CSV file for each type.

## Long values and Excel

An Excel cell can hold at most 32,767 characters. If an export includes longer values, the export results page shows a warning that lists them, and an Excel workbook export contains CSV files instead. Don't open these files in Excel: it cuts off the long values, and the rest of the data is lost when you save.

## Spreadsheet tools

In general, any spreadsheet tool that supports the above file format and character encoding requirements should work fine. We have some recommendations based on our testing and experiences:

**Google Sheets**

- Good for online/collaborative work.
- Works on all operating systems and browsers.
- Supports CSV export.
- Defaults to UTF-8 encoding.
- Free, but requires a Google account to use. In certain cases using a service like this may not be appropriate, especially if sensitive information is being entered.

**LibreOffice and OpenOffice**

- Good for offline/local work.
- Work on all operating systems.
- Supports saving as CSV.
- Supports UTF-8 encoding.
- Free to download.

**Numbers**

- Numbers-generated CSV sheets cannot have any excess, empty columns. These will cause the import to fail, so delete any unused columns entirely.