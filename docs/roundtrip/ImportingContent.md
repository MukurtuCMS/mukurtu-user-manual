---
tags:
    - roundtrip
---

# Importing Content Overview

!!! roles "User roles" 
    Administrator, Mukurtu manager, Roundtrip manager

This article will walk you through the general steps to import a metadata sheet and accompanying media assets. While the basic steps are the same for each content type, there are specifics about each type that are discussed in dedicated articles. Please refer to the article for the content type you are importing for more detail.

## Upload content

To import content, go to `/admin/import` or from the dashboard, select **Import**.

![The dashboard with the import link highlighted.](../_embeds/import-content-01.png)

The import page has two upload fields:

- **Metadata Files**: your metadata sheets. You can upload CSV, XLSX or ODS files. Each sheet in a workbook is imported as a separate file.
- **Media/Binary Files**: the media or binary files referenced in your metadata sheets. The maximum size per file is shown under the field.

You can upload multiple files in each field.

!!! requirement
    To upload media, you must upload an accompanying metadata sheet for the media asset that is separate from the content item. See [Importing Media Assets](../roundtrip/MediaFormatsFields.md) for instructions.

1. Under **Metadata Files**, select "Choose files" and select the sheets to upload.

2. Under **Media/Binary Files**, select "Choose files" and select the media files to upload.

When you are done, select "Next". To clear your uploads and start over, select "Reset".

![The import page showing two spreadsheets and 2 media assets selected for upload](../_embeds/import-content-02.png)

## Choose an import template

Once your files are uploaded, you need to select your desired import mapping. You can select an existing import template, and if needed, modify it or create a new one. See [Import Templates](ImportTemplates.md) for the full walkthrough, including saving your mapping as a reusable template.

![The file configuration page showing the spreadsheet file name, the import configuration drop down menu and the customize settings button](../_embeds/import-content-03.png)

Files are imported top to bottom. To change the order, drag the rows. Mukurtu also imports a file before any file that references it, so for example media assets are created before the content that uses them.

## Review and run import
After you choose a template, the file configuration page shows the content type and how many of its importable fields are mapped, for example "12 of 20 importable fields mapped (3 columns are not recognized)". To change the mapping, select "Customize Settings". When you're ready, select "Review Import".

![The updated file configuration page showing count of mapped fields and the newly saved template](../_embeds/import-content-12.png)

The review page lists each file with its import settings, destination type and number of rows.

!!! warning
    Once you start an import, you can't stop it, and there is no way to roll it back.

If everything looks correct, select "Start Import". Large imports run in batches with a progress bar.

![The import review page listing metadata and media files. The start import button is highlighted.](../_embeds/import-content-13.png)

When the import finishes, the results page shows "All files imported successfully." or "Some files failed to import." and lists the imported items. The status column shows new, updated and unchanged items. Select a title to view the item. If any rows failed, the **Failed files** table lists each file with its errors, starting with the spreadsheet row number (for example, "Row 4: ...").

To import more files, select "Start a new import". To go back to your uploaded files, select "Return to Uploaded Files".

![The results page with a success message and list of imported items](../_embeds/import-content-14.png)

This results page is only available right after the import runs. For a permanent history of every import you've run, see [Import Logs](ImportLogs.md).

