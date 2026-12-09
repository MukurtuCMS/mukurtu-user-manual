---
tags:
    - roundtrip
---

# Exporting Taxonomies

!!! roles "User roles"
    Administrator, Mukurtu manager, Roundtrip manager

Taxonomy terms, the vocabularies used for categories, languages, media tags, and other structured lists, are exported differently from content and media: there's no export list for taxonomy terms. Instead, you choose which vocabularies to export and run the export right away, similar to an [on the fly export](ExportingContent.md#run-an-on-the-fly-export-from-a-content-page) of content or media. For what an export setting controls, see [Export Settings](ExportSettings.md).

## Choose vocabularies to export

From your **Dashboard**, under **Roundtrip**, select **Export Taxonomy**.

1. Under **Taxonomies**, select the checkbox next to each vocabulary you want to export. You can select more than one.
2. Select "Configure Export".

![The Export Taxonomy page, listing every vocabulary as a checkbox, with Category selected.](../_embeds/exporting-taxonomies-start-01.png)

## Run the export

You'll land on the same export page used for [on the fly](ExportingContent.md#run-an-on-the-fly-export-from-a-content-page) content and media exports, showing a summary of the selected terms instead of an export list. Each term counts as one item. Choose a saved export setting and a file format, select "Start Export", then wait for the export to finish. You'll reach the same Export Results page described in [Run an on the fly export from a content page](ExportingContent.md#run-an-on-the-fly-export-from-a-content-page).

The export includes every term you have access to in the selected vocabularies, in tree order: each parent term comes before the terms nested under it, so you can import the file again as is.

![The export page showing "Exporting 1 selected item" for the selected vocabulary, with a saved CSV export setting selected and the Start Export button.](../_embeds/exporting-taxonomies-adhoc-01.png)

## Field mappings for taxonomy terms

Taxonomy terms need a saved export setting to run an export, the same as content and media. Each vocabulary has its own section in that setting's field mapping, such as **Taxonomy term: Category**. See [Export Settings](ExportSettings.md#field-mappings) for details.

The default export settings write term references, including each term's *Parent*, as term labels.
