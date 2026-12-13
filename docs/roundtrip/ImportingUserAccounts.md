---
tags:
    - roundtrip
    - users
---

# Importing User Accounts

!!! roles "User roles"
    Administrator

User accounts can be created and updated in bulk the same way as content, through the regular import wizard. See [Importing Content](ImportingContent.md) for the general steps.

!!! requirement
    Importing user accounts requires the separate *Import User Accounts* permission, in addition to general roundtrip access. This permission is restricted and isn't granted to the Mukurtu manager or Roundtrip manager roles by default.

## Choose the user import type

When configuring your import, select **User** as the import type.

![The import configuration page with User selected as Type.](../_embeds/importing-users-configure-01.png)

## Fields

- *Username*, *Email*, *Display Name*: standard account fields.
- *Account Status*: one of *Active*, *Blocked*, or *Pending* (case-insensitive). Leave blank to default new accounts to Active; updated accounts keep their current status if left blank.
- *Roles*: the site roles this user should have, by label (e.g. "Roundtrip Manager") or machine name (e.g. `mukurtu_roundtrip_manager`). Every user automatically gets the Authenticated user role; you don't need to include it.
- *Communities* and *Protocols*: the communities and protocols this user is a member of, and their role in each. Format: `CommunityName>role|role;AnotherCommunity>role`, separating multiple roles for the same group with `|` and multiple groups with your configured multi-value delimiter.
- *ID*, *UUID*: to update an existing account, include its ID or UUID. A username alone doesn't select an existing account.

!!! warning
    Passwords are never importable. There's no field for one, and no plaintext password is ever read from or written to an import file.

!!! requirement
    The Administrator role can never be assigned through an import, and neither can any role with site-wide administrative permissions, such as administering users, permissions, or site configuration. On a standard Mukurtu site, this includes the Mukurtu Manager role: assign it on the user's account page instead. A row that assigns one of these roles fails. The site's original UID1 administrator account can never be created or updated this way, regardless of who runs the import.

## Community and protocol membership

Granting a user membership in a community or protocol through an import requires the same "manage members" access you'd need to add that member manually. This is checked per group named in the *Communities*/*Protocols* columns, not just your general import permission, so a community or protocol's own stewards keep control over their own membership regardless of who else can run user imports.

Name communities and protocols by name or UUID, and roles by label or machine name. Capitalization doesn't matter. If a community, protocol, or role can't be found, or a name matches more than one, the row fails. Importing a membership for a group the user already belongs to replaces their roles in that group.

## Send account setup emails

On the review step, select the "Send account setup emails to newly created users" checkbox to email the standard "set your password" link to each newly created account that is Active and has an email address. Blocked and Pending accounts, and existing accounts that are updated, never receive this email.

![The import review page showing the Send account setup emails to newly created users checkbox.](../_embeds/importing-users-review-01.png)

## Results

User imports don't have a detailed per-row results list. Instead, the results page shows a simple count of accounts created, updated, and failed. For the full history of past import runs, see [Import Logs](ImportLogs.md).
