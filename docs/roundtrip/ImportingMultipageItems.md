---
tags:
    - roundtrip
---

# Importing Multipage Items

!!! roles "User roles"
    Administrator, Mukurtu manager, Roundtrip manager

Multipage items, such as yearbooks, scrapbooks, or photo albums, can be created and updated in bulk the same way as content, through the regular import wizard. See [Importing Content](ImportingContent.md) for the general steps.

!!! requirement
    The pages must exist before the multipage item that references them. You can import them earlier, or include them in the same import: Mukurtu imports the pages' file before the multipage items' file.

## Choose the import type

When configuring your import, select **Multipage Item** as the import type.

![The import configuration page with Multipage Item selected as Type.](../_embeds/importing-multipage-configure-01.png)

## Fields

- *Title*: required. Unlike creating a multipage item on the site, an import doesn't fill in the title from the first page.
- *Pages*: the content that makes up the item, referenced by title, ID, or UUID and separated with your configured multi-value delimiter. Pages appear in the order you list them here. Each page must:
    - Be a content type that's enabled for multipage items.
    - Not already be part of another multipage item.
    - Not be a community record.
    - Be listed only once.
    - Be content you have access to.
- *Author*, *Authored on*, *Language*, *Status*, *ID*, *UUID*: standard metadata and identifier fields, the same as content.

See [CSV Templates](CSVTemplates.md) for the full, current field list.
