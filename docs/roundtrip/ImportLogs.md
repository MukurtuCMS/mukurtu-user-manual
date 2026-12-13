---
tags:
    - roundtrip
---

# Import Logs

!!! roles "User roles"
    Administrator, Mukurtu manager, Roundtrip manager

Every import you run is recorded permanently, so you can look back at what was imported, when, and by whom, even after the run's own results page is gone.

## Find your import history

From your **Dashboard**, under **Roundtrip**, select **Import Logs**.

The list shows for each file processed by an import: *Date*, *Status* (Success or Failed), *Filename*, *Destination* (the content or entity type and bundle it targeted), and a summary of *Rows* (how many were created, updated, failed, or ignored). A file shows as Failed if any of its rows failed. Each sheet of an XLSX or ODS workbook has its own entry.

!!! requirement
    By default you only see your own import history. Users with the *View any Import Logs* permission, such as Mukurtu managers, can see everyone's, with an added *User* column showing who ran each import.

![The Import Logs page listing several past imports, including a failed run.](../_embeds/import-logs-list-01.png)

## Review a single import

Select "Details" next to an entry to see:

- A summary of the filename, destination, status, date, and row counts.
- A list of the items created and updated, linked to each one where possible.
- For a failed run, a **Failed rows** table with the row number in your spreadsheet (counting the header row as row 1) and the error message for each.

![The detail page for a failed import, showing the failed row and its error message.](../_embeds/import-logs-detail-01.png)
