---
tags:
    - communities, cultural protocols, and categories
---
# Create a Community and Initial Cultural Protocol

!!! User roles 
    Mukurtu manager

In Mukurtu 4, creating a new community will automatically prompt you to create a cultural protocol for that community. This article walks you through that initial setup. 

## Create a community

1. As a Mukurtu manager, from the dashboard, select **Add a Community**

    ![A screenshot of the Mukurtu dashboard with the add community button annotated with a red box.](../_embeds/create-community-01.png)

2. Enter a *community name* and *description*. You can use the *description* field to introduce your community, share background and history, information about who to contact with questions, and any other information you would like visitors to know. 

    ![The community creation form with Community name and description fields visible.](../_embeds/create-community-02.png)

3. In the *community page visibility field*, select **Community Only** or **Public**: 

    - **Community Only** limits community page access to community members only. 
    - **Public** allows public access to the community page.

    ![The community page visibility field with two radio buttons, one labeled community only and the other labeled public and a red arrow pointing to the buttons](../_embeds/create-community-03.png)

    !!! Note
        If community page visibility is set to "community only", and that community includes an open protocol, visitors will be able to see the community name, although they won't be able to access the community page itself. Unless that difference in access between the community and protocol pages is something you intentionally want, we recommend setting the community page visibility to "public" if it includes any open protocols.  

    !!! Note
        The "community only" page visibility setting also affects the community browse page `/community` and the "Browse by Community" block on the home page. Users who cannot view the community page will not be able to see the community listed in those locations.

4. Select the *membership display setting*. Choose one of: 

    - **Do not display any community members** does not display any community members on the community page.
    - **Only display community managers** displays community managers and not community members on the community page.
    - **Display all community members** displays all members on the community page.

    ![The membership display field](../_embeds/create-community-04.png)

At this point, you have the option to add community members and assign user roles. If you are currently unsure about role assignments, or you have not yet created the necessary user accounts, you can select "Save" at the top of the page and manage the community membership later. If you do this, you will not be able to add protocol members on the next page, as protocols are populated using the community membership. Group memberships can be edited at any time from their respective manage pages. See [Manage Community Members](../communities-cultural-protocols-categories/ManageCommunityMembershipAndRoles.md) and [Manage Protocol Members](../communities-cultural-protocols-categories/ManageProtocolMembershipandRoles.md) for more information.


### Add community members and assign roles  

Under Community Members, the role descriptions section describes community roles. It is there for reference while adding community members. You can collapse or expand it as needed.

![The community role descriptions](../_embeds/create-community-05.png)

1. To add new members, use the search bar to search for users. All users will display, and username will auto-filter as you type. 

    ![The member search bar with a user name partially entered, actively filtering users](../_embeds/create-community-07.png)

2. Select the user you want to add, and select "Add" to the right of the search bar. The user will appear in the table below. Repeat steps 1 and 2 to add additional members.

    ![The selected user in the search bar with the add button highlighted](../_embeds/create-community-06.png)

3. Select one or more user roles to for each new member by selecting the corresponding checkboxes. Select "Remove" to remove users from the group. 

    By default, the user that creates the community will be added to the community and assigned the community manager role. The community manager role cannot be removed from the creator in this form.


    ![The new member table with user roles checked. The remove box is highlighted](../_embeds/create-community-10.png)

    !!! requirement
        All users must be assigned at least one community role or the form will not save.

4. When you're finished, select "Save" at the top of the page 

## Create a protocol

Once you have created a community, you will be directed to create a cultural protocol for that community. Every community must have at least one cultural protocol. 

1. Name your cultural protocol. It's helpful to name the community associated with this protocol and indicate the type of access provided. For example, public collections at the Washington State University Library Manuscripts, Archives and Special Collections (WSU-MASC) might use the protocol, WSU-MASC Public.

2.  Under *Protocol Type*, select **strict** or **open**.

    - **Strict**: Items under strict protocol are only visible to logged in protocol members. The protocol page will not be visible to the public.
    - **Open**: Items under open protocol are accessible to all visitors, including those without user accounts.

    !!! Note
        If community page visibility is set to "community only", and that community includes an open protocol, visitors will be able to see the community name, although they won't be able to access the community page itself. Unless that difference in access between the community and protocol pages is something you intentionally want, we recommend setting the community page visibility to "public" if it includes any open protocols.

3. The *communities* field lists all parent communities. By default the protocol belongs to the community that was just created in the previous form. At times, however, related families, villages, clans, or other communities might want to manage access to certain shared pieces of content with the same set of protocols while keeping their communities distinct. This is possible by adding multiple communities to a protocol. This creates a shared protocol. 

    To create a shared protocol, select "Select communities."

    ![The select communities field with select communities selected.](../_embeds/create-community-16.png)
        
    In the community selection modal, select each additional community that will be sharing the protocol. Selected communities are outlined in green. You do not need to select the default parent community.
    
    ![The select community modal with a shared community selected in green](../_embeds/create-community-17.png)
    
    Select "Add communities."

    Two parent communities should now be listed in the *communities* field - the default parent community, and the newly added community.

    ![Communities field with two parent communities](../_embeds/create-community-18.png)

3. Add an optional description. Descriptions display on the protocol page and may include information about the purpose of the protocol, the type of content under this protocol, and who to contact if you have questions.

    ![The protocol form with protocol name, cultural protocol type and description fields visible](../_embeds/create-community-08.png)

4. Select the *membership display* setting. Choose from one of: 

    - **Do not display any protocol members** does not display any community members on the community page.
    - **Only display protocol stewards** displays community managers and not community members on the community page.
    - **Display all protocol members** displays all members on the community page.

    ![Screenshot of membership display setting.](../_embeds/create-protocol-21.png)

    At this point, if you have added community members in the previous form, you can add some or all of them to this protocol and assign protocol roles. If you do not have community members yet, or are currently unsure of role assignments, you can skip this step and manage protocol membership later. See [Manage Protocol Members](../communities-cultural-protocols-categories/ManageProtocolMembershipandRoles.md) for instructions.

    In the Protocol Members section, you can collapse and expand protocol role descriptions, which are there for reference as you add new members:

    ![Protocol user role descriptions.](../_embeds/create-community-09.png)

    !!! Requirement
        Users must be a member of the protocol's parent community before they can be enrolled in the protocol.

    !!! tip
        For more in-depth information about user roles, see [User Role Types](../users/index.md)

### Add protocol members and assign roles
    
5. To add new members, use the search bar to search for users. The community members that were added on the previous form will display, and options will narrow as you type. 

    ![The member search bar with a user name partially entered, actively filtering users](../_embeds/create-community-07.png)

6. Select the user you want to add, and select "Add" to the right of the search bar. The user will appear in the table below. Repeat steps 1 and 2 to add additional members.

    ![The selected user in the search bar with the add button highlighted](../_embeds/create-community-11.png)

7. Select one or more user roles to for each new member by selecting the corresponding checkboxes. Select "Remove" to remove users from the group. 

    ![The new member table with user roles checked. The remove box is highlighted](../_embeds/create-community-15.png)

    !!! requirement
        All users must be assigned at least one protocol role or the form will not save.
        
    By default, the user that creates the protocol will be added to the protocol and assigned the protocol steward role. The protocol steward role cannot be removed from the creator in this form.

8. Select either "Save and Create Another Protocol" if you have additional protocols to add, or "Save" if you are done. You can always add additional protocols later. These buttons are sticky at the top of the page.

    - "Save and create another protocol" generates a fresh form with a confirmation message.
    - "Save" takes you to the manage community page with a confirmation message.

    ![A screenshot of the top of the protocol form, with two buttons with a red box around them. One button says save and create another protocol. The other button says save.](../_embeds/create-community-12.png)

This is the manage community page with the confirmation message displayed. From this page you can edit your community, manage membership, manage the look and feel of the page, add cultural protocols, and manage Local Contexts labels and notices. Equivalent pages also exist for protocols, which are accessible in the "Cultural Protocols" section or from the dashboard. They allow for similar management by protocol stewards.
 
 ![A screenshot of the community manage page with a confirmation message](../_embeds/create-community-13.png)

This is the community page. It will be visible to community members. If it is a public page, it will be visible to all site visitors. 

![A screenshot of the newly created community page.](../_embeds/create-community-14.png)
