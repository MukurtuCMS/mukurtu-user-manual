---
tags:
    - roundtrip
---

# Export Settings

!!! roles "User roles"
    Administrator, Mukurtu manager, Roundtrip manager

An export setting is a saved, reusable configuration that controls which fields are included in an export and how their values are written. You choose the file type (CSV, Excel, or OpenDocument) on the export page each time you export. You can save several settings for different purposes, for example one for updating your own site and another for sharing a limited set of fields with an outside institution.

## Default export settings

Mukurtu ships with four ready-to-use export settings, shared with **All export users** so anyone with export access can use them right away. Each combines one of the two *identifier format* choices with one of the two *media asset packaging* choices described under [Configuration](#configuration) below:

| Setting | Identifiers | Media assets | Use it for |
|---|---|---|---|
| Default local settings (metadata only) | ID | Not included | Re-importing to the same site, metadata only |
| Default local settings (with media assets) | ID | Packaged | Re-importing to the same site, including media |
| Default external settings (metadata only) | UUID | Not included | Sharing metadata with an outside institution, no media |
| Default external settings (with media assets) | UUID | Packaged | Sharing with another site or organization, including media |

All four cover every content type, media type, taxonomy term, and other supported entity, so they're a good starting point to duplicate rather than build a setting from scratch.

## Create an export setting

The four default settings export every field for every content type, using a fixed set of choices for how references are exported. Create a custom setting instead when you need something different, for example:

- Exporting only a curated subset of fields, rather than everything.
- Renaming headers to match a specific partner's or tool's expected format.
- Changing how deeply a particular reference type is followed, such as exporting media as just an identifier instead of packaging the full asset.
- Using different formatting, such as a different delimiter, for a specific downstream tool.
- Keeping the setting visible to only you, rather than sharing it with all export users.

From your **Dashboard**, under **Roundtrip**, select **Export Settings**, then select "New export setting".

!!! tip
    You can also duplicate an existing setting as a starting point. Select "Duplicate" next to the setting you want to copy.

### General settings

- **Label**: the name shown when choosing between saved settings.
- **Description**: optional text shown alongside the name.
- **Visibility**: share the setting with all users who have roundtrip permissions, or keep it visible to "Only me".

![The general settings for a new export setting: Label, Description, and Visibility.](../_embeds/export-settings-general-01.png)

### Configuration

These settings control how references to other content are written in exported cells (for example, a taxonomy term or related content field). They don't affect the exported item's own ID or UUID columns, which are set in [Field mappings](#field-mappings) below.

- **Select the identifier format to export**: export the **ID** (suitable for importing back into the same site) or the **UUID** (preferable when sharing data with other sites).
- **Referenced content**, **Media**, **Taxonomy Terms**, **Users**, **Paragraphs**, and **Multipage Items** each control how that kind of reference is written to its cell. 
- **Referenced content**, **Media**, and **Paragraphs** share the same three depth options:
    - **Export the identifier**: only the ID or UUID is written to the cell. The referenced item itself is not included in the export.
    - **Export the identifier and include one level of referenced** items: the ID or UUID is written to the cell, and the referenced item is also exported. References within that item are not followed further.
    - **Export the identifier and include referenced** items **recursively**: the ID or UUID is written to the cell, and the referenced item is also exported, following its own references in turn.

    **Taxonomy Terms** offer those same three depth options, plus **Export the term label**, which writes the term's label instead of its identifier. This is useful when sharing data across sites where IDs may differ.

    **Users** only offer two choices, with no depth option: the identifier, or **Export the username**.

    **Multipage Items** also only offer two choices: the identifier, or **Export the identifier and include the referenced multipage item**, which also exports the multipage item as a separate row. There's no recursive option, since multipage items don't reference each other.

![The Configuration section, showing the identifier format and reference-depth options.](../_embeds/export-settings-configuration-01.png)

!!! warning
    Following references recursively can produce very large exports. Use it with caution.

- **Media asset packaging**: controls how files (audio, video, documents, images, and thumbnails) are included. It applies to every file and image field on every exported item, including media exported on its own, collection images, and community banners, whatever the **Media** setting above.
    - **Export the identifier only (no binary files)**: the cell holds the file's ID or UUID. Suitable when the files already exist on the destination site.
    - **Package the binary files and export the relative path**: each file is added to the export ZIP in a `files` folder (`thumbnails` for thumbnail fields), and the cell holds the file's name. Use this when moving content to another site or making a portable backup.
    - **Package the binary files and export the referenced file entity**: files are packaged the same way, each file's details are also exported as their own row, and the cell holds the file's numeric ID. Use this for full round-trip imports where file metadata must also be imported.

![The Media reference-depth options and the three Media asset packaging options.](../_embeds/export-settings-configuration-02.png)

### File format settings

- **Field delimiter**: separates columns. Defaults to a comma (`,`).
- **Field enclosure**: wraps field values. Defaults to a double quote (`"`).
- **Escape character**: escapes the enclosure character within a value. Defaults to a backslash (`\`).
- **Multi-value delimiter**: separates multiple values within a single field. Defaults to a semicolon (`;`).
- **Local Contexts delimiter**: separates parts of an exported Local Contexts label or notice value. Defaults to `>`.
- **Default text format**: the text format exported content is written in. Set the matching import template to the same value.

The field delimiter, enclosure, and escape character only apply to CSV exports. The multi-value and Local Contexts delimiters apply to every format.

![The File Format Settings section, showing the field delimiter, enclosure, escape character, and other formatting fields.](../_embeds/export-settings-csv-format-01.png)

### Field mappings

A new setting starts with every field included. When you create a setting, select "Save and map fields" to save it and choose its fields.

The setting's edit page has a **Field mapping** table with a row for each section and an "Edit [section] field mapping" link. Sections cover Digital Heritage, Dictionary Word, Person, Place, Collection, and Word List, with their related paragraphs, then one section for each other type, such as **Media: Image** or **Taxonomy term: Category**.

!!! tip
    Save any changes to the settings above before you edit a section.

On a section's page, each field has an **Export** checkbox and a *Column header label* you can edit to rename the column. Drag rows to reorder the columns. Select "Save field mapping" to save that section and return to the edit page. Select "Update" on the edit page to save the other settings.

![The Digital Heritage field mapping page, listing its fields with Export checkboxes and editable column header labels.](../_embeds/export-settings-field-mappings-01.png)

## Manage saved export settings

Saved settings appear on the export page. Settings you created show **Edit**, **Duplicate**, and **Delete**. Settings shared by others, including the four defaults, show only **Duplicate**, which creates a private copy named "Copy of" the original that you can edit. Users with the *Administer Import Templates* permission can also select "Manage saved export settings" from the export page to see every saved setting, its visibility, and description in one place.

![The Export Settings page, showing the four default settings with only Duplicate, and a saved setting with Edit, Duplicate, and Delete.](../_embeds/export-settings-collection-01.png)
