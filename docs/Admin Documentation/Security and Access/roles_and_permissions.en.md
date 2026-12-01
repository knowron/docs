# Roles and Permissions

Every user has one role. The role controls which features they can open and what they can do there. As an Admin, you decide which role each user gets.

## Default roles

| Role | Who it's for |
|---|---|
| **Admin** | Service and engineering managers who run KNOWRON for the organization. Full access, including users, workspaces, client spaces and settings. |
| **Editor** | Experienced service engineers and support staff who maintain content. No access to users, workspaces or settings. |
| **Contributor** | Line workers and technicians who suggest content. Their drafts go live once an Editor or Admin publishes them. |
| **Viewer** | Field technicians and service engineers. Can read all content and keep the logbook up to date. |

## Permissions by role

**Full**: create, edit, delete and view. **Drafts**: create drafts, and edit or delete your own drafts. **View**: read only. **—**: no access.

### Content

| Feature | Admin | Editor | Contributor | Viewer |
|---|---|---|---|---|
| Assistant & Search | View | View | View | View |
| Articles & Expert Answers | Full | Full | Drafts | View |
| Tutorials | Full | Full | Drafts | View |
| Documents | Full | Full | View | View |
| Product Lines | Full | Edit, view | View | View |
| Machine Inventory | Full | Full | View | View |
| Parts Inventory | Full | Full | View | View |
| Logbook | Full | Full | Create, view | Create, edit, view |
| Rate AI answers | ✅ | ✅ | — | ✅ |

### Administration

| Feature | Admin | Editor | Contributor | Viewer |
|---|---|---|---|---|
| Switch between assigned workspaces | ✅ | ✅ | ✅ | ✅ |
| Create, edit and delete workspaces | ✅ | — | — | — |
| Assign users to workspaces | ✅ | — | — | — |
| See cross-product documentation | ✅ | ✅ | ✅ | ✅ |
| Set up cross-product documentation | ✅ | — | — | — |
| Create and manage client spaces | ✅ | — | — | — |
| Insights | Full | Full | — | — |
| Search History | View | — | — | — |
| Invite and manage users | ✅ | — | — | — |
| Settings | ✅ | — | — | — |

### Notes

- **Drafts:** Contributors can write articles, expert answers and tutorials as drafts. Other users can't see a draft until an Editor or Admin publishes it. Contributors can edit or delete their own drafts, not anyone else's.
- **Articles and Expert Answers** use the same permissions. If a role can edit articles, it can also edit expert answers.

## Workspaces, client spaces and cross-product documentation

### Workspaces

A workspace is a set of product lines and machines. Users only see content from the workspaces you assign them to, and can switch between those workspaces.

Only Admins can create, edit and delete workspaces and assign users to them. You'll find this under `Admin Panel` > `Workspace Management`. For setup steps, see [Workspace Management](../../Features/workspace_management.md).

### Cross-product documentation

Cross-product documentation lets one product show the content of other products. For example, if several machines use the same gearbox, you can link each machine to the gearbox. Anyone who selects one of those machines in the Assistant, Search or Product Overview then gets the gearbox content too, without you uploading it twice.

Links work in one direction. If you link product A to product B, users who select A also see B's content, but users who select B don't see A's. Users only get content from linked products that are in their own workspaces. Links you set up on your own products also apply in your client spaces.

Only Admins can set up links:

1. Open `Admin Panel` > `Cross-product documentation`.
2. Select the product that should show the extra content.
3. Click `Edit Products`, select the products whose content it should include, and click `Save changes`.

### Client spaces

A client space is a separate area for one of your customers, partners or sites, with its own users. For details, see [Client Spaces in KNOWRON](../client_spaces.md).

If client spaces are enabled for you, Admins manage them from the `Admin Panel`:

- `Client Space Management`: create client spaces, invite users and pick their roles, assign licenses, and extend or upgrade trials.
- `Client Space Workspace Management`: choose which product lines and machines each client space can see.

Admins of a client space manage that space's users, but can't create client spaces or change what the client space can see.

## Role details

### Admin

Admins have full access. They manage users, workspaces, client spaces, cross-product documentation and settings, and they're the only users who can see Search History in Insights.

!!! warning
    Admins can see all content, including sensitive data, and control what everyone else can see. Only make someone an Admin if you trust them with that.

### Editor

Editors maintain content. They can create, edit, publish and delete articles, expert answers, tutorials, documents, machines, parts and logbook entries, and they review drafts from Contributors. They have full access to Insights, except Search History.

Editors can edit product lines but can't create or delete them. They can't manage workspaces, client spaces, cross-product documentation, users or settings.

### Contributor

Contributors can see everything a Viewer can. They can also submit articles, expert answers and tutorials as drafts, and add logbook entries.

### Viewer

Viewers can read all content, use the Assistant, rate AI answers, and add and update logbook entries. Most of your users will probably be Viewers.

## Customizing roles

If the default permissions don't fit how your team works, we can change what each role is allowed to do. Email [support@knowron.com](mailto:support@knowron.com) and tell us what you need.

## Changing a user's role

Only Admins can change a user's role. Users who need a different role have to ask an Admin.

1. Open `Admin Panel` > `User Management`.
2. In the user's row, click `Edit` under `Actions`.
3. Select the new `Role` and click `Update`.

The change takes effect immediately.

<!-- IMAGE: screen recording of changing a user's role in Admin Panel > User Management (the previous GIF, https://i.imgur.com/CdsfoEC.gif, showed the old UI) -->
