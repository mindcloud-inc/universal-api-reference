# <img src="https://images.mindcloud.co/apps/icons/favicon-help-blazemeter-com-48x48_1776283921057.png" alt="BlazeMeter logo" width="28" height="28"> BlazeMeter: Universal API

BlazeMeter is a performance testing platform for load, functional, API, and continuous testing workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/blazeMeter/latest
- **Category:** IT Operations / Observability
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.blazemeter.com
- **Vendor API docs:** https://help.blazemeter.com/apidocs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blazeMeter/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account from BlazeMeter. |
| [Get Account Functionalities](actions/get-account-functionalities.md) | read | Retrieves account functionalities from BlazeMeter. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from BlazeMeter. |

### Account Session

| Action | Operation | Description |
| --- | --- | --- |
| [Get Active Account Sessions Count](actions/get-active-account-sessions-count.md) | read | Retrieves the active session count for a BlazeMeter account. |

### Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Invitations](actions/list-account-invitations.md) | read | Retrieves account invitations from BlazeMeter. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Invoices](actions/list-account-invoices.md) | read | Retrieves account invoices from BlazeMeter. |

### Master

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace Active Masters Count](actions/get-workspace-active-masters-count.md) | read | Retrieves the active master count for a BlazeMeter workspace. |
| [List Masters](actions/list-masters.md) | read | Retrieves masters from BlazeMeter. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a project in BlazeMeter. |
| [Delete Project](actions/delete-project.md) | delete | Deletes a project from BlazeMeter. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from BlazeMeter. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from BlazeMeter. |
| [List User Projects](actions/list-user-projects.md) | read | Retrieves the current user's projects from BlazeMeter. |
| [Update Project](actions/update-project.md) | update | Updates a project in BlazeMeter. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Roles](actions/list-workspace-roles.md) | read | Retrieves available workspace roles from BlazeMeter. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Roles](actions/list-account-roles.md) | read | Retrieves available account roles from BlazeMeter. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Subscriptions](actions/list-account-subscriptions.md) | read | Retrieves account subscriptions from BlazeMeter. |

### Test

| Action | Operation | Description |
| --- | --- | --- |
| [List Tests](actions/list-tests.md) | read | Retrieves tests from BlazeMeter. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves current user details from BlazeMeter. |
| [List Workspace Users](actions/list-workspace-users.md) | read | Retrieves workspace users from BlazeMeter. |

### User Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create User API Key](actions/create-user-api-key.md) | create | Creates a user API key in BlazeMeter. |
| [Delete User API Key](actions/delete-user-api-key.md) | delete | Deletes a user API key from BlazeMeter. |
| [Get User API Key](actions/get-user-api-key.md) | read | Retrieves a user API key from BlazeMeter. |
| [List User API Keys](actions/list-user-api-keys.md) | read | Retrieves user API keys from BlazeMeter. |
| [Regenerate User API Key Secret](actions/regenerate-user-api-key-secret.md) | update | Regenerates a user API key secret in BlazeMeter. |
| [Update User API Key](actions/update-user-api-key.md) | update | Updates a user API key in BlazeMeter. |

### User Preference

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Preferences](actions/get-user-preferences.md) | read | Retrieves user preferences from BlazeMeter. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Users](actions/list-account-users.md) | read | Retrieves account users from BlazeMeter. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from BlazeMeter. |
| [Get Workspace Active Usage](actions/get-workspace-active-usage.md) | read | Retrieves active test usage for a BlazeMeter workspace. |

### Workspace Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace Tag](actions/create-workspace-tag.md) | create | Creates a workspace tag in BlazeMeter. |
| [Delete Workspace Tag](actions/delete-workspace-tag.md) | delete | Deletes a workspace tag from BlazeMeter. |
| [List Workspace Tags](actions/list-workspace-tags.md) | read | Retrieves workspace tags from BlazeMeter. |
| [Update Workspace Tag](actions/update-workspace-tag.md) | update | Updates a workspace tag in BlazeMeter. |

