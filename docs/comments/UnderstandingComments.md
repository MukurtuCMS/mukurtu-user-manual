---
tags:
    - publication tools
    - comments
    - content
---

# Understanding Comments

!!! roles "User roles" 
    Mukurtu manager, Protocol steward, Language steward, Authenticated users, Visitors

Mukurtu can let users leave comments on content, like a discussion thread below an item. Comments are available on collections, dictionary words, word lists, digital heritage items, person records, and place records. Who can see, post, and approve comments is controlled by settings at several levels that work together.

## Levels of settings

- **Site-wide settings** set the baseline for the whole site: whether commenting is on at all, whether comments need approval before they're visible, and whether visitors (people without an account) can view or post comments. Commenting is turned off site-wide when Mukurtu is installed. See [Configure Comments](ConfigureComments.md).
- **Cultural protocol settings** let each protocol tighten those defaults for its own content. Protocol stewards and language stewards can change them. See the *Comment Settings* section of [Edit Cultural Protocol Settings](../communities-cultural-protocols-categories/EditCulturalProtocolSettings.md#comment-settings).
- **Content type and item settings** control whether comments are open on a content type or a single item. Commenting is open by default. Changing these settings requires a site administrator.

Mukurtu applies these settings in that order: site-wide, then cultural protocol, then content type, then item. When an item belongs to multiple cultural protocols, or a protocol setting differs from the site-wide setting, the most restrictive option always wins. A protocol can require approval even if the site-wide setting doesn't, and can further restrict who can view or leave comments. A protocol can never loosen a restriction set site-wide or by another of the item's protocols.

## Who can view and post comments

Viewing and posting comments are controlled separately. Access for logged-in users is managed through their user role's permissions and the item's cultural protocol settings. Visitors are a special case: a Mukurtu manager can allow or prevent visitors from viewing comments and, separately, from leaving them, in the site-wide comment settings.

## Approval

When approval is required, a new comment isn't visible to other users until a reviewer approves it. See [Use Comments](UseComments.md) for what a commenter sees when this happens, and [Review Comments](ReviewComments.md) for how a reviewer approves or removes a pending comment.

Mukurtu managers and the stewards of an item's cultural protocols don't need approval for their own comments. Their comments are published right away.
