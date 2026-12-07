---
tags:
    - publication tools
    - submission forms
    - content
---

# Understanding Submission Forms

!!! roles "User roles" 
    Mukurtu manager

Mukurtu can provide submission forms that let users and visitors submit content for review and possible inclusion in the site. Submitters don't need to be members of a community or cultural protocol. Each Mukurtu content type, except articles and pages, has its own submission form.

To access submission form settings, from your **Dashboard**, under **Publication tools**, select **Submission Forms**, or go directly to `/admin/config/mukurtu/submissions`.

## Configure notifications

Administrators and Mukurtu managers receive a notification whenever someone submits content through a submission form. You can notify more people in the **Notifications** section of the **Submission Forms** page.

- **Add a reviewer**: search for a user by username to add them as a reviewer. Reviewers are given the Submission Reviewer role, which lets them see and edit pending submissions, and they're notified about new submissions. To publish a submission after assigning it to cultural protocols, a reviewer must also be a steward of those protocols.
- **Submission reviewers**: lists the reviewers you've added. To remove a reviewer, check "Remove" next to their name. Removing a reviewer also removes their Submission Reviewer role.
- *Additional email addresses to notify*: enter one email address per line. These addresses receive an email about each new submission. The people at these addresses still need an account with the right permissions to view the submissions.

Select "Save configuration" when done. Changes to reviewers apply when you save.

## Enable and configure submission forms

Submission forms are disabled by default. The **Submission Forms** page lists one form for each content type, with its *Label* and whether it's *Enabled*. To enable or configure a form, select "Edit" next to it.

From here you can change the form's name, enable or disable it, choose who can submit, add introductory and thank-you messages, and choose which fields and media types are included.

### Label

This is displayed at the top of the submission form. The default is "Submit a [content type]", for example "Submit a Digital Heritage".

### Enable the submission form

Check *Enable the submission form for this content type* to turn the form on. Uncheck it to turn the form off.

### Who can submit

There are two options for who can submit content through the form:

- **Visitors and authenticated users**: anyone can submit content, including visitors without a user account. This allows public submissions.
- **Authenticated users only**: only users who are logged in can submit content. This lets users submit content through a simpler process than the standard contributor permissions.

The default is **Authenticated users only**. Mukurtu updates the permissions for you when you save, so you don't need to change them on the permissions page.

### Ask submitters how they expect this item to be shared

Check this option to add an optional *How do you expect this item to be shared?* field to the form. Submitted content isn't assigned to a community or cultural protocol, so the submitter's answer can help the reviewer decide how to share it. This option is off by default, except on the digital heritage form.

### Introductory text

This is shown on the form above the *Title* field. Use it to explain what belongs on the form, any restrictions, or how submissions will be reviewed.

### Thank-you message

This is shown on the confirmation page after a successful submission. Use it to give submitters any information they need after they submit. If you leave it blank, a generic message is shown instead.

### Fields

The fields table lists every field in the content type, with these columns:

- *Field*: the field's name.
- *Include*: check a field to include it on the form. The *Title* field is always included.
- *Group*: the field group the field is shown in, if any.
- *Weight*: the field's order. You can also drag and drop rows to reorder them.

Include only the fields you need for a shorter, simpler submission form.

### Field groups

Field groups are optional collapsible sections that organize the fields on the form. New forms start with the same groups as the content type's regular create and edit forms. For each group you can set:

- *Group label*: the name shown on the form.
- *Collapsed by default*: whether the section starts closed.
- *Parent group*: another group to nest this one inside.

Select "Add group" to create a new group. A field that isn't assigned to a group appears on the form outside of any group.

### Allowed media types

Choose which kinds of media submitters can attach. By default, all media types are allowed. For example, you might not allow large video files or embedded content from other sites. This setting only applies to content types that include a media field on their submission form.

## Links to submission forms

Once a submission form is enabled, select "View form" next to it on the **Submission Forms** page to open it. Copy the form's address from your browser to share it or link to it from other pages. Submission form addresses follow the pattern `/submit/node/[content-type]`.
