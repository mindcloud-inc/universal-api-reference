# <img src="https://images.mindcloud.co/apps/icons/aspera_1776367875229.jpeg" alt="Aspera on Cloud logo" width="28" height="28"> Aspera on Cloud: Universal API

REST API for IBM Aspera on Cloud files, packages, workspaces, users, and admin resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/asperaOnCloud/latest
- **Category:** Content & Files / Storage
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ibm.com/cloud/aspera
- **Vendor API docs:** https://developer.ibm.com/apis/catalog/aspera--aspera-on-cloud-api/Introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Packages](actions/get-packages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/asperaOnCloud/actions/get-packages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Client Access Key

| Action | Operation | Description |
| --- | --- | --- |
| [List Client Access Keys](actions/get-client-access-keys.md) | read | Retrieves client access keys from Aspera on Cloud. |

### Dropbox Membership

| Action | Operation | Description |
| --- | --- | --- |
| [List Dropbox Members](actions/get-dropbox-memberships.md) | read | Retrieves shared inbox members from Aspera on Cloud. |

### Node

| Action | Operation | Description |
| --- | --- | --- |
| [Get Node](actions/get-node-by-id.md) | read | Retrieves a node from Aspera on Cloud. |
| [List Nodes](actions/get-nodes.md) | read | Retrieves nodes from Aspera on Cloud. |

### Package

| Action | Operation | Description |
| --- | --- | --- |
| [Create Package](actions/add-package.md) | create | Creates a new package in Aspera on Cloud. |
| [Delete Package](actions/delete-package.md) | delete | Deletes a package from Aspera on Cloud. |
| [Get Package](actions/get-package-by-id.md) | read | Retrieves a package from Aspera on Cloud. |
| [List Packages](actions/get-packages.md) | read | Retrieves packages from Aspera on Cloud. |
| [Update Package](actions/update-package.md) | update | Updates a package in Aspera on Cloud. |

### Shared Inbox

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shared Inbox](actions/add-dropbox.md) | create | Creates a new shared inbox in Aspera on Cloud. |
| [Get Shared Inbox](actions/get-dropbox-by-id.md) | read | Retrieves a shared inbox from Aspera on Cloud. |
| [List Shared Inboxes](actions/get-dropboxes.md) | read | Retrieves shared inboxes from Aspera on Cloud. |

### Usage Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Usage Reports](actions/get-usage-reports.md) | read | Retrieves usage reports from Aspera on Cloud. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/add-user.md) | create | Creates a new user in Aspera on Cloud. |
| [Delete User](actions/delete-user.md) | delete | Deletes a user from Aspera on Cloud. |
| [Get User](actions/get-user-by-id.md) | read | Retrieves a user from Aspera on Cloud. |
| [List Users](actions/get-users.md) | read | Retrieves users from Aspera on Cloud. |
| [Update User](actions/update-user.md) | update | Updates a user in Aspera on Cloud. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/add-workspace.md) | create | Creates a new workspace in Aspera on Cloud. |
| [Delete Workspace](actions/delete-workspace.md) | delete | Deletes a workspace from Aspera on Cloud. |
| [Get Workspace](actions/get-workspace-by-id.md) | read | Retrieves a workspace from Aspera on Cloud. |
| [List Workspaces](actions/get-workspaces.md) | read | Retrieves workspaces from Aspera on Cloud. |
| [Update Workspace](actions/update-workspace.md) | update | Updates a workspace in Aspera on Cloud. |

### Workspace Membership

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Members](actions/get-workspace-memberships.md) | read | Retrieves workspace members from Aspera on Cloud. |

