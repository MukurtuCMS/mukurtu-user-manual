---
tags:
    - publication tools
    - publishing workflows
    - content
---

# Understanding Publishing Workflows

!!! roles "User roles" 
    Mukurtu manager, Protocol steward, Language steward, Contributor, Curator, Language contributor

A publishing workflow controls the states content can be in, such as draft or published, and who can move content from one state to another. Mukurtu ships with two workflows: the default content workflow and the editorial workflow. A Mukurtu manager chooses which one is active. See [Configure Publishing Workflows](ConfigurePublishingWorkflows.md).

The active workflow applies to content that belongs to cultural protocols. Articles and pages always use the default content workflow.

## Default content workflow

This is the workflow that's active when Mukurtu is installed. Anyone who can edit an item can publish it, with no separate review step. New content is set to *Published* unless you choose otherwise.

### Publication states

There are three states:

- Draft
- Published
- Archived

### Transitions

There are four possible transitions between those states:

| From                          | To        | Transition name   | User              |
|-------------------------------|-----------|-------------------|-------------------|
| Draft, Published              | Draft     | Save as Draft     | Author, Steward   |
| Draft, Published, Archived    | Published | Publish           | Author, Steward   |
| Published                     | Archived  | Archive           | Mukurtu manager   |
| Archived                      | Draft     | Restore to Draft  | Mukurtu manager   |

### Who can do what

- Anyone who can edit an item, such as its author or a protocol or language steward, can use "Save as Draft" and "Publish".
- Mukurtu managers who can view an item can use "Archive" and "Restore to Draft".
- Administrators can use every transition on all content.

----------

## Editorial workflow

This workflow supports a more formal editorial process, where a protocol or language steward reviews content before it's published. New content is set to *Draft* unless you choose otherwise.

### Publication states

There are five states:

- Draft
- Awaiting Review
- Edits Needed
- Published
- Archived

### Transitions

There are eight possible transitions between those states:

| From                                                      | To               | Transition name     | User                     |
|-----------------------------------------------------------|------------------|---------------------|--------------------------|
| Draft, Awaiting Review, Edits Needed, Published           | Draft            | Save as Draft       | Author, Steward          |
| Draft, Awaiting Review                                    | Awaiting Review  | Submit for Review   | Author, Steward          |
| Awaiting Review, Published                                | Edits Needed     | Needs edits         | Steward                  |
| Edits Needed                                              | Awaiting Review  | Resubmit for review | Author, Steward          |
| Draft, Awaiting Review, Edits Needed, Published, Archived  | Published        | Publish             | Steward                  |
| Published                                                 | Archived         | Archive             | Steward, Mukurtu manager |
| Archived                                                  | Draft            | Restore to Draft    | Steward, Mukurtu manager |
| Published, Archived                                       | Awaiting Review  | Return to Review    | Steward                  |

### Who can do what

- Content authors can use "Save as Draft", "Submit for Review", and "Resubmit for review".
- Protocol stewards and language stewards can use every transition.
- Mukurtu managers who can view an item can use "Archive" and "Restore to Draft".
- Administrators can use every transition on all content.

----------

## Changing states from the content list

On the [content page](../content-types/index.md) and in **My content**, each item's actions menu lists only the transitions you're allowed to use on that item.

The content page also has bulk actions for "Publish", "Archive", and "Restore to Draft". These are the same in both workflows. The editorial-only transitions aren't available as bulk actions. Mukurtu checks each selected item separately, so an item you can't change is skipped.

## Notifications

Mukurtu sends a notification when content is submitted for review, published, archived, or returned to draft. The item's author and the stewards of its cultural protocols receive it. When content is published, the managers of its communities are also notified. You aren't notified about changes you make yourself, except that authors get a confirmation when they submit their own content for review.

These notifications are in the **Publishing** category. See [Manage Email Notification Preferences](../users/ManageEmailNotificationPreferences.md) to choose which ones also send you an email.
