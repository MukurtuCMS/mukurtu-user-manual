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

If some content is in states the new workflow doesn't have, Mukurtu shows how many items are in each state and asks you to confirm. Select "Switch workflow" to move those items to Draft and switch, or select "Cancel" to keep the current workflow. Items that already have a published version stay published. Each moved item gets a revision log note saying why it moved.

!!! requirement
    A workflow needs a state with the machine name `archived` before it can be active.

When a workflow becomes active, any of its transitions that no role can use yet get the roles of the matching transition in the previously active workflow. For example, a new workflow's "Create New Draft" transition gets the roles that could use "Save as Draft".

!!! warning
    Only one workflow can be active at a time. It applies to all content that belongs to cultural protocols. You can't use the default workflow for some of these content types and the editorial workflow for others. Articles and pages always use the default content workflow, whichever workflow is active.

## Create a custom workflow

If neither built-in workflow fits your community's needs, you can create your own.

1. On the **Publishing workflow** page, select "Create new workflow".
2. Enter a *Workflow name*, then select "Save". The workflow's edit page opens, with the Draft and Published states already in place.
3. Select "Add a new state" to add each state your process needs, including Archived. Enter a *State label*, then select "Save".
4. Select "Add a new transition" to add each transition. Enter a *Transition label*, choose the states it goes *From* and *To*, then select "Save".
5. Choose who can use each transition. See [Choose who can use each transition](#choose-who-can-use-each-transition).
6. Select "Save".

Your new workflow appears in the table on the **Publishing workflow** page. To use your workflow, [make it active](#choose-the-active-workflow). The workflow's edit page doesn't assign content types. The active workflow applies to all content that belongs to cultural protocols.

Any unpublished state other than Draft and Archived works as a review state, like Awaiting Review in the editorial workflow. Content in a review state appears in the **Review queue**, and protocol stewards are notified when content enters one.

!!! tip
    You can also duplicate an existing workflow, including the default or editorial workflow, as a starting point. Select "Duplicate" in the *Actions* column next to the workflow you want to copy. Enter a *Name* for the copy, and Mukurtu fills in the machine name as you type. Then select "Duplicate". The copy starts with the same roles allowed to use each transition as the original.

## Choose who can use each transition

!!! roles "User roles"
    Mukurtu manager

On a workflow's edit page, the **Transition permissions** section has two tables: *Site roles* and *Protocol roles*. Each row is a transition, and each column is a role. Select a checkbox to let that role use the transition, then select "Save". A protocol role applies only in the cultural protocols where a user has that role. Administrators can use every transition, so they aren't listed. A transition you add starts with no roles selected, so only administrators can use it until you select roles here. Users only see the review panel's note box and buttons on an item when they can use at least one transition out of its current state.

## Edit or delete a workflow

Custom workflows can be edited or deleted using the "Edit" and "Delete" links in the *Actions* column. You can't delete the active workflow or its Archived state. Make a different workflow active first.

!!! requirement
    The default and editorial workflows that ship with Mukurtu can't be edited or deleted from this page. To make changes, duplicate one of them and edit the copy.
