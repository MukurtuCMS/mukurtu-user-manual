---
tags:
    - roundtrip
    - taxonomies
---

# Importing Taxonomy Terms

!!! roles "User roles"
    Administrator, Mukurtu manager, Roundtrip manager

Taxonomy terms, the vocabularies used for categories, languages, media tags, and other structured lists, are imported the same way as content: through the regular import wizard. See [Importing Content](ImportingContent.md) for the general steps.

## Choose a taxonomy import type

When configuring your import, select **Taxonomy term** as the import type. Under *Sub-type*, select the specific vocabulary you're importing into (Category, Language, Media Tag, Subject, and so on).

!!! tip
    The [CSV Templates](CSVTemplates.md) reference page groups vocabularies into just **Category** and **Other Taxonomies**, since most vocabularies share the same fields. That grouping only avoids listing the same fields many times. When you configure an actual import, select your real vocabulary from the full list.

![The import configuration page with Taxonomy term selected as Type and Category selected as Sub-type, with Name and Description mapped.](../_embeds/importing-taxonomy-configure-01.png)

## Fields

Every vocabulary has these fields:

- *Term ID*: the term's numeric identifier, assigned by the system.
- *UUID*: the term's unique identifier, assigned by the system.
- *Locale*: the term's language code.
- *Name*: the term's label.
- *Description*: optional text, not normally shown to visitors.
- *Parent*: the term this term is nested under, as a UUID, term ID, or name. Leave it blank for a top-level term. See [Importing nested terms](#importing-nested-terms).
- *Default translation*: included in exports and import templates, but never imported. Mukurtu sets it automatically.

Some vocabularies have extra fields:

- Category: *Thumbnail Image* (File ID and Alternative text).
- Language: *Language code*.

See [CSV Templates](CSVTemplates.md) for the full, current field list for any specific vocabulary.

## Importing nested terms

The *Parent* field only works in a vocabulary that allows nested terms. Vocabularies are flat by default. To allow nesting, see [Nested Taxonomies](../taxonomies/NestedTaxonomies.md). In a flat vocabulary, Mukurtu imports every term at the top level.

- A parent can be on any row of the file, before or after the terms nested under it.
- A term can have only one parent.
- A parent name must match exactly one term in the vocabulary. If two terms share a name, use the parent's UUID or term ID instead.
- If Mukurtu can't find a parent, it imports the term at the top level and shows a warning on the import results page.

Exports list terms in tree order, with parents before the terms nested under them, so you can import an exported file again as is.
