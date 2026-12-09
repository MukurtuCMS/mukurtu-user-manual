---
tags:
    - roundtrip
---

# Exporting Media

!!! roles "User roles"
    Administrator, Mukurtu manager, Roundtrip manager

Media assets can be exported on their own, or included when exporting the content they belong to. 

## Add media to an export list

Media assets don't have their own full page with an "Add to Export List" option the way content does. Instead, add media to an export list from the media library.

From your **Dashboard**, under **Media**, select **Manage Media**.

![The Manage Media page listing a media item, with an "Add to export list" button in its Operations column.](../_embeds/exporting-media-manage-media-01.png)

- To add a single item, select "Add to export list" from its actions menu.
- To add multiple items at once, select the items you want, then choose "Add to export list" from the bulk actions menu.
- To take items back out of a list, select "Remove from export list" from an item's actions menu, or from the bulk actions menu.

![Three media items selected in Manage Media, with "Add to export list" chosen in the bulk Action dropdown.](../_embeds/exporting-media-manage-media-02.png)

Next, choose an existing export list, or create a new one. See [Add a single item](UsingExportLists.md#add-a-single-item) for more information.

![The Add to Export List form for a media item, with an existing export list selected.](../_embeds/exporting-media-add-to-list-01.png)

## Run an on the fly export

An on the fly export skips export lists entirely: you export one or more media items right away, without saving them anywhere first.

- Select "Export" from a media item's actions menu.
- To export multiple items at once, select the items you want, then choose "Export" from the bulk actions menu.

Either way, you'll land on the same export page, progress screen, and results page described in [Run an on the fly export from a content page](ExportingContent.md#run-an-on-the-fly-export-from-a-content-page).

## Media included with content

When you export content whose **Media** setting (see [Configuration](ExportSettings.md#configuration)) is set to include the referenced media, that media is exported automatically along with it. It isn't folded into the content's own row: each media type is exported separately, using that type's own field mapping, as its own file in a CSV export (for example, `Media - Image.csv`) or its own sheet in an Excel or OpenDocument workbook. You don't need to separately add that media to your export list for this to happen.

## Media asset packaging

Whether the actual files are bundled with the export, or just their identifiers, is controlled by **Media asset packaging** in the export setting you use (see [Configuration](ExportSettings.md#configuration)). When files are packaged, the export ZIP holds:

- The files of Image, Audio, Video, Document, and 3D Model media, in a `files` folder.
- Thumbnails, including those of Remote Video, SoundCloud, and External Embed media, in a `thumbnails` folder.

Remote Video, SoundCloud, and External Embed media store a URL or embed code rather than a file, so only their thumbnails are packaged.
