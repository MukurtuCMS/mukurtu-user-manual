---
tags:
    - publication tools
    - publishing workflows
    - content
---

# Configure Publishing Workflows

!!! roles "User roles" 
    Mukurtu manager

Mukurtu ships with two ready-to-use publishing workflows: the [default content workflow](UseDefaultWorkflow.md) and the [editorial workflow](UseEditorialWorkflow.md). A Mukurtu manager chooses which one is active, and can also create custom workflows if neither built-in option fits.

## Choose the active workflow

1. From your **Dashboard**, under **Publication tools**, select **Publishing workflow**, or go directly to `/admin/config/mukurtu/workflow-settings`.
2. In the workflow table, select the radio button in the *Active* column next to the workflow you want to use.
3. Select "Save configuration".

!!! warning
    Only one workflow can be active at a time. It applies to all content that belongs to cultural protocols. You can't use the default workflow for some of these content types and the editorial workflow for others. Articles and pages always use the default content workflow, whichever workflow is active.

## Create a custom workflow

If neither built-in workflow fits your community's needs, you can create your own.

1. Select "Create new workflow".
2. Enter a *Workflow name*, then add the states and transitions your process requires.
3. Select "Save".

Your new workflow appears in the table on the **Publishing workflow** page.

!!! tip
    You can also duplicate an existing workflow, including the default or editorial workflow, as a starting point. Select "Duplicate" in the *Actions* column next to the workflow you want to copy. The copy is named "Copy of" followed by the original workflow's name.

!!! warning
    Making a custom workflow active doesn't apply it to any content type. Content keeps using the default content workflow. Contact your site administrator if you need a custom workflow applied to content.

## Edit or delete a workflow

Custom workflows can be edited or deleted using the "Edit" and "Delete" links in the *Actions* column.

!!! requirement
    The default and editorial workflows that ship with Mukurtu can't be edited or deleted from this page. To make changes, duplicate one of them and edit the copy.
