---
tags:
    - publication tools
    - comments
    - content
---

# Configure Comments

!!! roles "User roles" 
    Mukurtu manager

Site-wide comment settings set the baseline for commenting across the whole site. For how these interact with cultural protocol settings, see [Understanding Comments](UnderstandingComments.md).

## Access the site-wide comment settings

From your **Dashboard**, under **Publication tools**, select **Site-wide comment settings**, or go directly to `/admin/config/mukurtu/commenting/settings`.

## Settings

### Site Wide Commenting

Enable or disable commenting for the entire site. When disabled, no content accepts comments, whatever its own settings are. This setting is *Disabled* when Mukurtu is installed, so you need to enable it before anyone can comment.

### Require Approval for Comments

When enabled, new comments are held for review and aren't visible to other users until they're approved. When disabled, comments are published right away, unless a cultural protocol the content belongs to requires approval. A protocol's approval requirement always overrides this setting. This setting is *Enabled* by default.

### Allow visitors to view comments

Allow visitors (users without an account) to read comments on content. This controls the *Access comments* permission for the Anonymous User role. This setting is on by default.

### Allow visitors to leave comments

Allow visitors to post comments. This option is only available when visitors can also view comments. It controls the *Post comments* permission for the Anonymous User role. This setting is off by default.

### Require email address from visitors who leave comments

When enabled, visitors must provide an email address to post a comment. The address is kept private and isn't shown publicly. This option is only available when visitors can leave comments. This setting is on by default.

Select "Save configuration" when done.
