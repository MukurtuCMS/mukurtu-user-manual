---
tags:
    - taxonomies
    - categories
---

# Nested Taxonomies

!!! roles "User roles"

    Administrator, Mukurtu manager

Nested taxonomies allow you to sub-categorize the terms within a vocabulary. For example, in the location taxonomy, you could have a broad geographic location and smaller areas nested under that location:

- Hawaii

    - Hawaii Island
        - Hilo
            - Keaukaha
        - Kona
        - Ka'u

    - Kaua'i
        - Lihu'e
        - Waimea
    - O'ahu
        - Ko'olau
        - Wai'anae
    
## Enable nested taxonomies

Nested taxonomies are disabled by default, and must be enabled for each vocabulary. To enable, from the **Dashboard** navigate to **Taxonomies** and select **Manage Taxonomies**. Select the desired vocabulary, then select "Edit."

![A taxonomy with the edit tab selected](../_embeds/nested-tax-01.png)

Scroll to the bottom of the form, toggle "off" flat taxonomy and save.

![The taxonomy edit form with flat taxonomy toggled off](../_embeds/nested-tax-02.png)

## Arranging terms

Return to the vocabulary page. Four way arrows next to each term are now visible. The terms are ordered alphabetically by default. 

Select the arrows to drag terms up and down to create your desired order and side-to-side to nest them under other terms.

 Nesting a parent term under another term will move child terms along with the parent. 
 
 To reset to alphabetical, select the three dots next to the "Save" button in the top right corner. A warning  will display. Select "Reset to alphabetical" to proceed.

![The vocabulary page with terms that have been reordered and nested. The "reset to alphabetical" button is exposed and highlighted](../_embeds/nested-tax-03.png)

!!! Warning

    There is no easy way to return to the order you had before resetting to alphabetical. You will have to manually customize the vocabulary order again so make sure this is what you want to do.

### Deleting or merging parent terms 
When a parent term is deleted, a warning says that child terms will move up a step in the hierarchy. When a parent term is merged with another term, the child terms will sit under the merged term. In both cases child terms are preserved. See [Managing Taxonomies](ManagingTaxonomies.md) for more on merging and deleting terms

## Nested taxonomy display and behavior

A nested taxonomy's structure is indicated in several ways throughout the site:

### Term pages
On a vocabulary term page, breadcrumbs at the top of the page shows parent terms. On the right, child and siblings terms are also listed.
Parent terms will display all content referencing nested terms on their term page, even if the parent term was not specifically assigned to the content. Content items themselves do not display parent terms.

![A taxonomy term page with sample content. The breadcrumbs are highlighted at the top left and related terms highlighted on the right](../_embeds/nested-tax-04.png)

### Taxonomy pages
Taxonomy pages display all the terms within a specific vocabulary (ie. location, language, keyword) in their nested structure. The one exception to this is taxonomy terms used in inaccessible content (i.e. private protocols)

![A vocabulary page listing all the terms in the vocabulary in their nested structure](../_embeds/nested-tax-05.png)

### Taxonomic fields
Taxonomic fields (fields that reference a taxonomy) display the vocabulary list in its nested structure. When a nested term is selected, its path is displayed throughout search, and after selection.

![The location field showing the vocabulary terms from the location taxonomy in its nested structure.](../_embeds/nested-tax-06.png)
![The location field mid-search, showing relevant search results with nested terms displaying their path.](../_embeds/nested-tax-10.png)
![The location field once a term is selected. The path is displayed alongside the term](../_embeds/nested-tax-07.png)

### Categories and languages
Nested categories appear as nested checkboxes in the digital heritage item form. Nested languages appear as nested radio dials in the dictionary word form. 
![The categories field of a digital heritage item in its nested structure](../_embeds/nested-tax-08.png)

### Search facets
Search facets that reference taxonomies will display any nested terms upon search submission on `/browse`, `/dictionary` and `/digital-heritage`. 

![The browse page with the category search facet highlighted. The facet displays nested categories](../_embeds/nested-tax-09.png)

### Media warnings for child terms
Media tags can also be nested. When content warnings are created from nested media tags, and a nested term is selected, any warnings associated with its parent terms are also applied and displayed. See [Media Warnings](../media/MediaContentWarnings.md)

![Media warnings from nested media tags displaying on an image. The parent tag's warning displays above the child tag's warning](../_embeds/nested-tax-11.png)





