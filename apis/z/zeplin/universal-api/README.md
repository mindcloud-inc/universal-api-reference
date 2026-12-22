# <img src="https://images.mindcloud.co/apps/icons/716ae55a149ff63038853cb19d0c17676d406676-1200x600_1775141441515.jpeg" alt="Zeplin logo" width="28" height="28"> Zeplin: Universal API

Manage Zeplin screens, notes, annotations, projects, and design system data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zeplin/latest
- **Actions:** 121
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://zeplin.io
- **Vendor API docs:** https://docs.zeplin.dev/reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (121)

### Color

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Colors](actions/list-project-colors.md) | read | Retrieves a list of project colors from Zeplin. |
| [List Styleguide Colors](actions/list-styleguide-colors.md) | read | Retrieves a list of styleguide colors from Zeplin. |

### Component

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Component](actions/get-project-component.md) | read | Retrieves a project component from Zeplin. |
| [Get Styleguide Component](actions/get-styleguide-component.md) | read | Retrieves a styleguide component from Zeplin. |
| [List Project Components](actions/list-project-components.md) | read | Retrieves a list of project components from Zeplin. |
| [List Screen Components](actions/list-screen-components.md) | read | Retrieves a list of screen components from Zeplin. |
| [List Styleguide Components](actions/list-styleguide-components.md) | read | Retrieves a list of styleguide components from Zeplin. |

### Component Section

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Component Sections](actions/list-project-component-sections.md) | read | Retrieves a list of project component sections from Zeplin. |
| [List Styleguide Component Sections](actions/list-styleguide-component-sections.md) | read | Retrieves a list of styleguide component sections from Zeplin. |

### Component Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Component Latest Version](actions/get-project-component-latest-version.md) | read | Retrieves the latest project component version from Zeplin. |
| [Get Styleguide Component Latest Version](actions/get-styleguide-component-latest-version.md) | read | Retrieves the latest styleguide component version from Zeplin. |

### Connected Component

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Connected Components](actions/list-project-connected-components.md) | read | Retrieves a list of project connected components from Zeplin. |
| [List Styleguide Connected Components](actions/list-styleguide-connected-components.md) | read | Retrieves a list of styleguide connected components from Zeplin. |

### Design Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Design Tokens](actions/list-project-design-tokens.md) | read | Retrieves a list of project design tokens from Zeplin. |
| [List Styleguide Design Tokens](actions/list-styleguide-design-tokens.md) | read | Retrieves a list of styleguide design tokens from Zeplin. |

### Flow Board

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Flow Board](actions/get-project-flow-board.md) | read | Retrieves a project flow board from Zeplin. |
| [List Project Flow Boards](actions/list-project-flow-boards.md) | read | Retrieves a list of project flow boards from Zeplin. |

### Flow Board Connector

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Flow Board Connector](actions/get-project-flow-board-connector.md) | read | Retrieves a project flow board connector from Zeplin. |
| [List Project Flow Board Connectors](actions/list-project-flow-board-connectors.md) | read | Retrieves a list of project flow board connectors from Zeplin. |

### Flow Board Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Flow Board Groups](actions/list-project-flow-board-groups.md) | read | Retrieves a list of project flow board groups from Zeplin. |

### Flow Board Node

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Flow Board Node](actions/get-project-flow-board-node.md) | read | Retrieves a project flow board node from Zeplin. |
| [List Project Flow Board Nodes](actions/list-project-flow-board-nodes.md) | read | Retrieves a list of project flow board nodes from Zeplin. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Notification](actions/get-user-notification.md) | read | Retrieves an user notification from Zeplin. |
| [List User Notifications](actions/list-user-notifications.md) | read | Retrieves a list of user notifications from Zeplin. |

### Object Reference

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization Webhook](actions/create-organization-webhook.md) | create | Creates a new organization webhook in Zeplin. |
| [Create Project Color](actions/create-project-color.md) | create | Creates a new project color in Zeplin. |
| [Create Project Webhook](actions/create-project-webhook.md) | create | Creates a new project webhook in Zeplin. |
| [Create Screen](actions/create-screen.md) | create | Creates a new screen in Zeplin. |
| [Create Screen Annotation](actions/create-screen-annotation.md) | create | Creates a new screen annotation in Zeplin. |
| [Create Screen Comment](actions/create-screen-comment.md) | create | Creates a new screen comment in Zeplin. |
| [Create Screen Note](actions/create-screen-note.md) | create | Creates a new screen note in Zeplin. |
| [Create Screen Version](actions/create-screen-version.md) | create | Creates a new screen version in Zeplin. |
| [Create Styleguide Color](actions/create-styleguide-color.md) | create | Creates a new styleguide color in Zeplin. |
| [Create Styleguide Webhook](actions/create-styleguide-webhook.md) | create | Creates a new styleguide webhook in Zeplin. |
| [Create User Webhook](actions/create-user-webhook.md) | create | Creates a new user webhook in Zeplin. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Zeplin. |

### Organization Billing Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Billing](actions/get-organization-billing.md) | read | Retrieves organization billing details from Zeplin. |

### Organization Member

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Organization Member](actions/invite-organization-member.md) | create | Invites a member to a Zeplin organization. |
| [List Organization Members](actions/list-organization-members.md) | read | Retrieves a list of organization members from Zeplin. |
| [Remove Organization Member](actions/remove-organization-member.md) | delete | Removes a member from a Zeplin organization. |
| [Update Organization Member](actions/update-organization-member.md) | update | Updates an existing organization member in Zeplin. |

### Organization Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves a list of organizations from Zeplin. |

### Organization Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Organization Webhook](actions/delete-organization-webhook.md) | delete | Deletes an existing organization webhook from Zeplin. |
| [Get Organization Webhook](actions/get-organization-webhook.md) | read | Retrieves an organization webhook from Zeplin. |
| [List Organization Webhooks](actions/list-organization-webhooks.md) | read | Retrieves a list of organization webhooks from Zeplin. |
| [Update Organization Webhook](actions/update-organization-webhook.md) | update | Updates an existing organization webhook in Zeplin. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Pages](actions/list-project-pages.md) | read | Retrieves a list of project pages from Zeplin. |
| [List Styleguide Pages](actions/list-styleguide-pages.md) | read | Retrieves a list of styleguide pages from Zeplin. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Zeplin. |
| [List Organization Member Projects](actions/list-organization-member-projects.md) | read | Retrieves a list of organization member projects from Zeplin. |
| [List Organization Projects](actions/list-organization-projects.md) | read | Retrieves a list of organization projects from Zeplin. |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of projects from Zeplin. |
| [List Styleguide Linked Projects](actions/list-styleguide-linked-projects.md) | read | Retrieves a list of styleguide linked projects from Zeplin. |
| [List User Projects](actions/list-user-projects.md) | read | Retrieves a list of user projects from Zeplin. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Zeplin. |

### Project Color

| Action | Operation | Description |
| --- | --- | --- |
| [Update Project Color](actions/update-project-color.md) | update | Updates an existing project color in Zeplin. |

### Project Component

| Action | Operation | Description |
| --- | --- | --- |
| [Update Project Component](actions/update-project-component.md) | update | Updates an existing project component in Zeplin. |

### Project Member

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Project Member](actions/invite-project-member.md) | create | Invites a member to a Zeplin project. |
| [List Project Members](actions/list-project-members.md) | read | Retrieves a list of project members from Zeplin. |
| [Remove Project Member](actions/remove-project-member.md) | delete | Removes a member from a Zeplin project. |

### Project Spacing Token

| Action | Operation | Description |
| --- | --- | --- |
| [Update Project Spacing Token](actions/update-project-spacing-token.md) | update | Updates an existing project spacing token in Zeplin. |

### Project Text Style

| Action | Operation | Description |
| --- | --- | --- |
| [Update Project Text Style](actions/update-project-text-style.md) | update | Updates an existing project text style in Zeplin. |

### Project Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Project Webhook](actions/delete-project-webhook.md) | delete | Deletes an existing project webhook from Zeplin. |
| [Get Project Webhook](actions/get-project-webhook.md) | read | Retrieves a project webhook from Zeplin. |
| [List Project Webhooks](actions/list-project-webhooks.md) | read | Retrieves a list of project webhooks from Zeplin. |
| [Update Project Webhook](actions/update-project-webhook.md) | update | Updates an existing project webhook in Zeplin. |

### Screen

| Action | Operation | Description |
| --- | --- | --- |
| [Get Screen](actions/get-screen.md) | read | Retrieves a screen from Zeplin. |
| [List Project Screens](actions/list-project-screens.md) | read | Retrieves a list of project screens from Zeplin. |
| [Update Screen](actions/update-screen.md) | update | Updates an existing screen in Zeplin. |

### Screen Annotation

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Screen Annotation](actions/delete-screen-annotation.md) | delete | Deletes an existing screen annotation from Zeplin. |
| [Get Screen Annotation](actions/get-screen-annotation.md) | read | Retrieves a screen annotation from Zeplin. |
| [List Screen Annotations](actions/list-screen-annotations.md) | read | Retrieves a list of screen annotations from Zeplin. |
| [Update Screen Annotation](actions/update-screen-annotation.md) | update | Updates an existing screen annotation in Zeplin. |

### Screen Annotation Note Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Screen Annotation Note Types](actions/list-screen-annotation-note-types.md) | read | Retrieves screen annotation note types from Zeplin. |

### Screen Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Screen Comment](actions/delete-screen-comment.md) | delete | Deletes an existing screen comment from Zeplin. |
| [Update Screen Comment](actions/update-screen-comment.md) | update | Updates an existing screen comment in Zeplin. |

### Screen Note

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Screen Note](actions/delete-screen-note.md) | delete | Deletes an existing screen note from Zeplin. |
| [Get Screen Note](actions/get-screen-note.md) | read | Retrieves a screen note from Zeplin. |
| [List Screen Notes](actions/list-screen-notes.md) | read | Retrieves a list of screen notes from Zeplin. |
| [Update Screen Note](actions/update-screen-note.md) | update | Updates an existing screen note in Zeplin. |

### Screen Section

| Action | Operation | Description |
| --- | --- | --- |
| [Get Screen Section](actions/get-screen-section.md) | read | Retrieves a screen section from Zeplin. |
| [List Screen Sections](actions/list-screen-sections.md) | read | Retrieves a list of screen sections from Zeplin. |

### Screen Variant Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Screen Variant](actions/get-screen-variant.md) | read | Retrieves a screen variant from Zeplin. |
| [List Screen Variants](actions/list-screen-variants.md) | read | Retrieves a list of screen variants from Zeplin. |

### Screen Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Screen Version](actions/get-latest-screen-version.md) | read | Retrieves the latest screen version from Zeplin. |
| [Get Screen Version](actions/get-screen-version.md) | read | Retrieves a screen version from Zeplin. |

### Screen Version Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Screen Versions](actions/list-screen-versions.md) | read | Retrieves a list of screen versions from Zeplin. |

### Spacing Section

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Spacing Sections](actions/list-project-spacing-sections.md) | read | Retrieves a list of project spacing sections from Zeplin. |
| [List Styleguide Spacing Sections](actions/list-styleguide-spacing-sections.md) | read | Retrieves a list of styleguide spacing sections from Zeplin. |

### Spacing Token

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Spacing Tokens](actions/list-project-spacing-tokens.md) | read | Retrieves a list of project spacing tokens from Zeplin. |
| [List Styleguide Spacing Tokens](actions/list-styleguide-spacing-tokens.md) | read | Retrieves a list of styleguide spacing tokens from Zeplin. |

### Styleguide

| Action | Operation | Description |
| --- | --- | --- |
| [Get Styleguide](actions/get-styleguide.md) | read | Retrieves a styleguide from Zeplin. |
| [List Organization Member Styleguides](actions/list-organization-member-styleguides.md) | read | Retrieves a list of organization member styleguides from Zeplin. |
| [List Organization Styleguides](actions/list-organization-styleguides.md) | read | Retrieves a list of organization styleguides from Zeplin. |
| [List Styleguides](actions/list-styleguides.md) | read | Retrieves a list of styleguides from Zeplin. |
| [List User Styleguides](actions/list-user-styleguides.md) | read | Retrieves a list of user styleguides from Zeplin. |
| [Update Styleguide](actions/update-styleguide.md) | update | Updates an existing styleguide in Zeplin. |

### Styleguide Color

| Action | Operation | Description |
| --- | --- | --- |
| [Update Styleguide Color](actions/update-styleguide-color.md) | update | Updates an existing styleguide color in Zeplin. |

### Styleguide Component

| Action | Operation | Description |
| --- | --- | --- |
| [Update Styleguide Component](actions/update-styleguide-component.md) | update | Updates an existing styleguide component in Zeplin. |

### Styleguide Member

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Styleguide Member](actions/invite-styleguide-member.md) | create | Invites a member to a Zeplin styleguide. |
| [List Styleguide Members](actions/list-styleguide-members.md) | read | Retrieves a list of styleguide members from Zeplin. |
| [Remove Styleguide Member](actions/remove-styleguide-member.md) | delete | Removes a member from a Zeplin styleguide. |

### Styleguide Spacing Token

| Action | Operation | Description |
| --- | --- | --- |
| [Update Styleguide Spacing Token](actions/update-styleguide-spacing-token.md) | update | Updates an existing styleguide spacing token in Zeplin. |

### Styleguide Text Style

| Action | Operation | Description |
| --- | --- | --- |
| [Update Styleguide Text Style](actions/update-styleguide-text-style.md) | update | Updates an existing styleguide text style in Zeplin. |

### Styleguide Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Styleguide Webhook](actions/delete-styleguide-webhook.md) | delete | Deletes an existing styleguide webhook from Zeplin. |
| [Get Styleguide Webhook](actions/get-styleguide-webhook.md) | read | Retrieves a styleguide webhook from Zeplin. |
| [List Styleguide Webhooks](actions/list-styleguide-webhooks.md) | read | Retrieves a list of styleguide webhooks from Zeplin. |
| [Update Styleguide Webhook](actions/update-styleguide-webhook.md) | update | Updates an existing styleguide webhook in Zeplin. |

### Text Style

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Text Styles](actions/list-project-text-styles.md) | read | Retrieves a list of project text styles from Zeplin. |
| [List Styleguide Text Styles](actions/list-styleguide-text-styles.md) | read | Retrieves a list of styleguide text styles from Zeplin. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Zeplin. |
| [List Organization Aliens](actions/list-organization-aliens.md) | read | Retrieves a list of organization aliens from Zeplin. |

### User Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Update User Notification](actions/update-user-notification.md) | update | Updates an existing user notification in Zeplin. |
| [Update User Notification Settings](actions/update-user-notification-settings.md) | update | Updates user notification settings in Zeplin. |

### User Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User Webhook](actions/delete-user-webhook.md) | delete | Deletes an existing user webhook from Zeplin. |
| [Get User Webhook](actions/get-user-webhook.md) | read | Retrieves an user webhook from Zeplin. |
| [List User Webhooks](actions/list-user-webhooks.md) | read | Retrieves a list of user webhooks from Zeplin. |
| [Update User Webhook](actions/update-user-webhook.md) | update | Updates an existing user webhook in Zeplin. |

### Variable Collection

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Variable Collections](actions/list-project-variable-collections.md) | read | Retrieves a list of project variable collections from Zeplin. |
| [List Styleguide Variable Collections](actions/list-styleguide-variable-collections.md) | read | Retrieves a list of styleguide variable collections from Zeplin. |

### Workflow Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Workflow Statuses](actions/list-organization-workflow-statuses.md) | read | Retrieves a list of organization workflow statuses from Zeplin. |

