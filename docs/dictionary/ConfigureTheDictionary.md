---
tags:
    - dictionary
    - taxonomies
---
# Configure the Dictionary

!!! roles "User Role"
    Mukurtu manager

While the dictionary works with its default configurations, its settings can be customized to improve user experience and accuracy in front-end display. This article covers adding a language (required), customizing the glossary order, and configuring the dictionary's default language.

## Add a language

All dictionary words must be associated with one language, and that language must be listed in the language taxonomy list. Languages can be added to the language list in two ways:

- When a digital heritage item is created, if the language field has been used, those languages will be included in the languages list. See [Create a Digital Heritage Item](../digital-heritage-items/CreateDHItem.md) for more information.
- Manually adding a language to the list.

To add a language to the list, first navigate to the language taxonomy page. 

1. From the dashboard, select **manage taxonomies**.

![The dashboard with "Manage Taxonomies" highlighted](../_embeds/language-add-01.png)

2. Scroll down to the language taxonomy, and select "List terms".

![The taxonomy page listing all taxonomies. The language taxonomy and its corresponding List terms button are highlighted.](../_embeds/language-add-01.1.png)

Or go directly to `/admin/structure/taxonomy/manage/language/overview`.

If the language you want to use is already listed, no further action is needed.
If the language is not already listed, select "Add Term".

![Screenshot of the language list with the add term button indicated.](../_embeds/language-add-02.png)

In the *Name* field enter the language name as you want it to appear on the site. 

You can also add a *language code*, which tells screen readers and browsers what language this is. To find your language's code, search the [ISO 639-3 code table](https://iso639-3.sil.org/code_tables/639/data). If your language doesn't have a code, use a private-use code that starts with x-, such as x-mylang. Leave blank if you're not sure.

If your language reads right to left (i.e. Arabic, Hebrew or Persian) enable the *Read right to left* toggle so that the language is laid out correctly.

The *Description* field is optional, and can include information about the language, i.e., its history, regions where the language is spoken, related languages and dialects, etc. This will be displayed in the language's term page.

When ready:

- If you need to add more languages, select "Save" and the page will reload so you can continue to add more terms.
- If you do not need to add more languages, click "Save and go to list" from the more actions menu (indicated by the three dots next to the "Save" button) to return to the language list.

![Screenshot of the add language form with the name field and save buttons indicated.](../_embeds/language-add-03.png)

In either case, a confirmation message will be displayed, and you can now use this language when creating dictionary words.

![Screenshot of the language list with a success message and newly added language indicated.](../_embeds/language-add-04.png)


## Define the glossary order

As you create dictionary words, an index of characters will form at the top of the dictionary page. You can use the default unicode or alphabetical order to sort them, or you can define their order using the dictionary glossary order settings.

![The dictionary with the glossary index indicated](../_embeds/language-add-05.png)

From the dashboard, select **Dictionary glossary order**

![The dashboard with dictionary glossary order link indicated](../_embeds/language-add-06.png)

You will see a list of glossary entries. Glossary entries indicate the first character of a dictionary word and are either auto-populated based on the first character of the word or customized in the glossary entry field in the dictionary word form. You will only see glossary entries for existing dictionary words. 

!!! Tip
    For more on the glossary entry field, see [Create a Dictionary Word](../dictionary/CreateDictionaryWord.md#glossary-entry)

The index can be arranged by the default unicode/alphabetical order, or by an order you define.

To do so, select one of:

- **Default sort** (unicode/alphabetical order) This will sort the index by the default unicode/alphabetical order.
- **User-defined sort** (drag to reorder below) This will allow you to create a custom order.

If you selected user-defined sort, the index will reflect the order indicated in the glossary entry list below. To reorder the glossary list, drag the characters into the preferred order and select "Save Configuration." 

![The dictionary glossary order page with the sort mode and glossary indicated. The user defined glossary has been reordered. A message indicates unsaved changes. The save configuration button is also indicated.](../_embeds/language-add-07.png)

The glossary order in the dictionary will reflect the custom order you indicated.

![The dictionary reflecting the saved glossary order.](../_embeds/language-add-08.png)

If you need to reset the glossary entry order back to the default, select the "more actions" menu and select "reset order to alphabetical." 

![The dictionary glossary order page with the more actions menu expanded. "Reset order to alphabetical" is indicated](../_embeds/language-add-09.png)

## Languages settings

### Set a default language

Languages can be added to the language taxonomy list by using the language field in digital heritage items. As more content is added, the potential for several language terms grows. By default, all of these terms will be available in the dictionary. 

![The dictionary word form displaying several languages](../_embeds/language-add-10.png)

This can lead to confusion, especially if there are different names or spellings for the same language. To mitigate this, you can select the exact language terms you would like to use when creating dictionary words.

From the dashboard, scroll down to Content Settings. Select **Dictionary language settings**. You will see a list of languages available for use in the dictionary.

![The dashboard with dictionary language settings indicated.](../_embeds/language-add-11.png)

Check the box next to the language(s) you would like to use in the dictionary. When saved, you will see only the selected language in a dictionary word form, and no others.

![A list of language taxonomy terms with checkboxes to the left of each language. One language is checked.](../_embeds/language-add-12.png)

### Set fields in the word's language

Certain fields are always marked as being in the word's language (the term, alternate spellings, word entries, and sample sentences), so a screen reader pronounces them with that language's rules instead of the site language. The fields below are usually written in the site's language, so they are not marked by default. You can override that default by selecting them here. Any selected fields will be read in the word's language instead.

 - definition
 - pronunciation
 - translation
 - word origin

 ![These fields can be set to the word's language rather than the site's language: definition, pronunciation, translation, word origin](../_embeds/language-add-14.png)

 Leave the rest clear: marking text with the wrong language is worse for a screen reader user than not marking it at all. Marking has an effect only on words whose language has a Language code set. See [Add a language](#add-a-language) to set a language code.

When you're done, select "Save Configuration." A success message will display.
