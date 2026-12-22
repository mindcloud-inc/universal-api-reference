# <img src="https://images.mindcloud.co/apps/icons/browser-use-logo-1-vectorized_1791206621449.png" alt="Browser Use logo" width="28" height="28"> Browser Use: Universal API

Browser Use provides managed AI browser automation, persistent browser sessions, profiles, workspaces, files, and account billing APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/browserUse/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://browser-use.com
- **Vendor API docs:** https://docs.browser-use.com/cloud/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Billing](actions/get-account-billing.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserUse/actions/get-account-billing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Account Billing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Billing](actions/get-account-billing.md) | read | Retrieves account billing details from Browser Use. |

### Browser Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Browser Session](actions/create-browser-session.md) | create | Creates a browser session in Browser Use. |
| [Get Browser Session](actions/get-browser-session.md) | read | Retrieves a browser session from Browser Use. |
| [List Browser Sessions](actions/list-browser-sessions.md) | read | Retrieves browser sessions from Browser Use. |
| [Stop Browser Session](actions/stop-browser-session.md) | update | Stops a browser session in Browser Use. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Create Profile](actions/create-profile.md) | create | Creates a profile in Browser Use. |
| [Delete Profile](actions/delete-profile.md) | delete | Deletes an existing profile from Browser Use. |
| [Get Profile](actions/get-profile.md) | read | Retrieves a profile from Browser Use. |
| [List Profiles](actions/list-profiles.md) | read | Retrieves profiles from Browser Use. |
| [Update Profile](actions/update-profile.md) | update | Updates an existing profile in Browser Use. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create | Creates a session or dispatches a task in Browser Use. |
| [Delete Session](actions/delete-session.md) | delete | Deletes an existing session from Browser Use. |
| [Get Session](actions/get-session.md) | read | Retrieves a session from Browser Use. |
| [List Sessions](actions/list-sessions.md) | read | Retrieves sessions from Browser Use. |
| [Stop Session](actions/stop-session.md) | update | Stops a session or running task in Browser Use. |

### Session Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Session Messages](actions/list-session-messages.md) | read | Retrieves session messages from Browser Use. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create | Creates a workspace in Browser Use. |
| [Delete Workspace](actions/delete-workspace.md) | delete | Deletes an existing workspace from Browser Use. |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Browser Use. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from Browser Use. |
| [Update Workspace](actions/update-workspace.md) | update | Updates an existing workspace in Browser Use. |

### Workspace File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Workspace File](actions/delete-workspace-file.md) | delete | Deletes a workspace file from Browser Use. |
| [List Workspace Files](actions/list-workspace-files.md) | read | Retrieves workspace files from Browser Use. |

### Workspace File Upload Url

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace File Upload URLs](actions/create-workspace-file-upload-urls.md) | create | Retrieves presigned upload URLs for workspace files from Browser Use. |

### Workspace Size

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace Size](actions/get-workspace-size.md) | read | Retrieves workspace storage usage from Browser Use. |

