# Roles and Permissions

Each user has one role per workspace. The role controls which features the user can open and what they can do there.

New workspaces come with the default roles below. Admins can change the permissions of any role except Admin. See [Customizing roles](#customizing-roles).

!!! info "Roles are per workspace"
    Every [client space](../client_spaces.md) has its own set of roles. Being an Editor in your main workspace doesn't make you an Editor in a client space. The roles available to you depend on your plan.

## Default roles

| Role | Who it's for |
|---|---|
| **Admin** | Service and engineering managers who run the workspace. Full access, including users, roles, workspaces, client spaces and settings. |
| **Editor** | Experienced service engineers and support staff who maintain content. No access to users, workspaces or settings. |
| **Contributor** | Line workers and technicians who suggest content. Their drafts go live once an Editor or Admin publishes them. |
| **Viewer** | Field technicians and service engineers. Can read all content and keep the logbook up to date. |
| **External User** | Customers, partners and distributors. Can read published content. |
| **Free User** | Users in free client spaces. Can read core content and use the Assistant. |

## Permissions by role

**Full**: create, edit, delete and view. **Drafts**: create drafts, and edit or delete your own drafts. **View**: read only. **—**: no access.

### Content

| Feature | Admin | Editor | Contributor | Viewer | External User | Free User |
|---|---|---|---|---|---|---|
| Ask Assistant & Search | View | View | View | View | View | View |
| Articles & Expert Answers | Full | Full | Drafts | View | View | View |
| Tutorials | Full | Full | Drafts | View | View | View |
| Documents | Full | Full | View | View | View | View |
| Internal documents | View | View | View | View | — | — |
| Product Lines | Full | Edit, view | View | View | View | View |
| Machine Inventory | Full | Full | View | View | View | View |
| Spare Parts | Full | Full | View | View | — | View |
| Logbook & Service Reports | Full | Full | Create, view | Create, edit, view | — | — |
| Rate AI answers | ✅ | ✅ | — | ✅ | — | — |

### Administration

| Feature | Admin | Editor | Contributor | Viewer | External User | Free User |
|---|---|---|---|---|---|---|
| Switch between your workspaces | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Create, edit and delete workspaces | ✅ | — | — | — | — | — |
| Assign users to workspaces | ✅ | — | — | — | — | — |
| See cross-product documentation | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Set up cross-product documentation | ✅ | — | — | — | — | — |
| Create client spaces | ✅ | — | — | — | — | — |
| Manage client spaces | ✅ | — | — | — | — | — |
| Insights | Full | Full | — | — | — | — |
| Conversation history | View | — | — | — | — | — |
| Invite and manage users | ✅ | — | — | — | — | — |
| Edit roles and permissions | ✅ | — | — | — | — | — |
| Workspace settings | ✅ | — | — | — | — | — |

### Notes

- **Drafts:** Contributors can write articles, expert answers and tutorials as drafts. Other users can't see a draft until an Editor or Admin publishes it. Contributors can edit or delete their own drafts, not anyone else's.
- **Articles and Expert Answers** use the same permissions. If a role can edit articles, it can also edit expert answers.
- **Internal documents** are visible to everyone in your organization except External Users and Free Users.
- **Service Reports** use the logbook permissions. If you can view the logbook, you can view service reports. If you can add logbook entries, you can create service report templates.

## Workspaces, client spaces and cross-product documentation

### Workspaces

A workspace is a set of product lines and machines. Users only see content from the workspaces they're assigned to.

All users can switch between the workspaces they belong to. Only Admins can create, edit or delete workspaces, choose which product lines and machines they include, and assign users to them. For setup steps, see [Workspace Management](../../Features/workspace_management.md).

### Cross-product documentation

Cross-product documentation links product lines so that content for one product line also shows up under the others. This is useful when several products share parts or manuals.

Anyone who can see a product line also sees the content linked to it. Only Admins can create, change or remove links.

!!! info "Needs to be enabled"
    Cross-product documentation is off by default. Once we turn it on for your main workspace, your client spaces get it too. [Contact us](mailto:support@knowron.com) to enable it.

### Client spaces

A client space is a separate area in your KNOWRON account for a customer, partner or site. It has its own users, roles and content. For details, see [Client Spaces in KNOWRON](../client_spaces.md).

Admins in your main workspace can:

- create client spaces
- choose which product lines and machines each client space gets
- manage users and roles in your client spaces
- extend or upgrade trial client spaces

Admins inside a client space manage that space's users and content. They can't create client spaces of their own, and they can't see your main workspace.

All other users in a client space have the role they were given there. That role only applies inside that client space.

## Role details

### Admin

Admins have full access to the workspace. They manage users, roles, permissions, workspaces, client spaces and settings, and they're the only users who can see the full conversation history in Insights.

!!! warning
    Admins can see all content, including sensitive data, and control what everyone else can see. Only make someone an Admin if you trust them with that.

### Editor

Editors maintain content. They can create, edit, publish and delete articles, expert answers, tutorials, documents, machines, spare parts and logbook entries, and they review drafts from Contributors. They have full access to Insights, except conversation history.

Editors can edit product lines but can't create or delete them. They can't manage workspaces, client spaces, cross-product documentation, users, roles or settings.

### Contributor

Contributors can see everything a Viewer can. They can also submit articles, expert answers and tutorials as drafts, and add logbook entries.

### Viewer

Viewers can read all content, use the Assistant, rate AI answers, and add and update logbook entries. Most users in a typical workspace are Viewers.

### External User

External Users are people outside your organization, such as customers or distributors. They can read published content and use the Assistant. They can't see internal documents, the logbook or spare parts.

### Free User

Free Users can read product lines, documents, articles, tutorials, machines and spare parts, and use the Assistant. This role is mostly used in free client spaces.

## Customizing roles

Admins can add or remove permissions for any role, with two restrictions:

- Only Admins can change the Admin role.
- You can't give a role a permission you don't have yourself.

If you need a role we don't offer, [contact us](mailto:support@knowron.com).

## Changing a user's role

!!! note "Admins only"
    By default, only Admins can change a user's role. If you need a different role, ask an Admin in your workspace.

1. In the Control Suite, open the `Admin Panel` and go to `Users`.
2. Open the user's details.
3. Select the new role and save. The change takes effect the next time the user loads KNOWRON.

<!-- IMAGE: screen recording of changing a user's role in Admin Panel > Users (the previous GIF, https://i.imgur.com/CdsfoEC.gif, showed the old UI) -->

## Related pages

- [Workspace Management](../../Features/workspace_management.md)
- [Client Spaces in KNOWRON](../client_spaces.md)
- [Content Visibility Control](../../Features/content_visibility.md)
- [Admin Panel](../../Features/adminpanel.md)
