---
tags:
    - roundtrip
    - communities, cultural protocols, and categories
---

# Importing Communities and Cultural Protocols

!!! roles "User roles"
    Administrator, Mukurtu manager, Roundtrip manager

Communities and cultural protocols can be created and updated in bulk the same way as content, through the regular import wizard. See [Importing Content](ImportingContent.md) for the general steps.

## Choose the import type

When configuring your import, select **Community** or **Cultural Protocol** as the import type.

![The import configuration page with Cultural Protocol selected as Type.](../_embeds/importing-protocols-configure-01.png)

!!! requirement
    Creating a new cultural protocol requires Community Manager access to the community it will belong to, the same as creating one manually. Users without that access won't see **Cultural Protocol** as an available import type.

## Fields

Communities and cultural protocols share most of the same fields:

- *Name*, *Description*: basic identifying information.
- *Sharing Protocol*: the community's or protocol's own access mode.
- *Banner Image*, *Thumbnail Image*: each uses two columns:
    - *> File ID*: the image's media item, as its media ID, UUID, or name. Despite the column name, this is the media item, not the uploaded file, so import the image as media first.
    - *> Alternative text*: updates the alt text of that media item. You need permission to edit the media item.

    The columns named just *Banner Image* and *Thumbnail Image* are included in exports but not imported.

- *Featured Content*: content featured on the community or protocol page.
- *Membership Display*: whether the member list is shown publicly.
- *Local Contexts API key*, *Local Contexts Description*: for connecting to a Local Contexts Hub project. See [Understanding the Local Contexts Hub](../local-contexts/index.md).
- *Authored by*, *Created*, *Published*, *Locale*, *ID*, *UUID*: standard metadata and identifier fields, the same as content. *Default translation* is included in exports but never imported.

Cultural protocols also have:

- *Communities*: the community or communities the protocol belongs to.
- *Comments Require Approval*, *Comments Status*, *Who can view comments*, *Who can leave comments*: the protocol's comment settings. See the *Comment Settings* section of [Editing Cultural Protocol Settings](../communities-cultural-protocols-categories/EditCulturalProtocolSettings.md#comment-settings).

Community-specific:

- *Community Type*: the community's type taxonomy term.

See [CSV Templates](CSVTemplates.md) for the full, current field list.
