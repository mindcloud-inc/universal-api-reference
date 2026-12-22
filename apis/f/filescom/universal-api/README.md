# <img src="https://images.mindcloud.co/apps/icons/images-12_1774552937346.png" alt="Files.com logo" width="28" height="28"> Files.com: Universal API

Store files, manage folders, automate transfers, and orchestrate secure file operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/filescom/latest
- **Category:** Content & Files / Storage
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.files.com/
- **Vendor API docs:** https://www.files.com/docs/sdk-and-apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Site](actions/get-site.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/filescom/actions/get-site/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (38)

### Automation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Automation](actions/get-automation.md) | read | Finds an automation in Files.com by ID. |
| [List Automations](actions/list-automations.md) | read | Retrieves automations from a Files.com site. |
| [Run Automation Now](actions/run-automation-now.md) | update | Manually runs an automation in Files.com. |

### Bundle

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bundle](actions/get-bundle.md) | read | Finds a share link in Files.com by ID. |
| [List Bundles](actions/list-bundles.md) | read | Retrieves share links from a Files.com site. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Begin File Upload](actions/begin-file-upload.md) | create | Begins a file upload in Files.com. |
| [Copy File or Folder](actions/copy-file-or-folder.md) | create | Copies a file or folder within Files.com. |
| [Delete File or Folder](actions/delete-file-or-folder.md) | delete | Deletes a file or folder from Files.com. |
| [Get File Download Link](actions/get-file-download-link.md) | read | Retrieves a file download link from Files.com. |
| [Get File or Folder Metadata](actions/get-file-or-folder-metadata.md) | read | Finds a file or folder in Files.com by path. |
| [Update File or Folder Metadata](actions/update-file-or-folder-metadata.md) | update | Updates file or folder metadata in Files.com. |

### File Action

| Action | Operation | Description |
| --- | --- | --- |
| [Move File or Folder](actions/move-file-or-folder.md) | update | Moves a file or folder within Files.com. |

### File Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List File Comments](actions/list-file-comments.md) | read | Retrieves file comments by path from Files.com. |

### File History

| Action | Operation | Description |
| --- | --- | --- |
| [List File History](actions/list-file-history.md) | read | Retrieves history for a file from Files.com. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Files.com. |
| [List Folder Contents](actions/list-folder-contents.md) | read | Retrieves folder contents by path from Files.com. |

### Folder History

| Action | Operation | Description |
| --- | --- | --- |
| [List Folder History](actions/list-folder-history.md) | read | Retrieves history for a folder from Files.com. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Finds a group in Files.com by ID. |
| [List Groups](actions/list-groups.md) | read | Retrieves group records from a Files.com site. |

### History Event

| Action | Operation | Description |
| --- | --- | --- |
| [List History](actions/list-history.md) | read | Retrieves site action history from Files.com. |

### Login History

| Action | Operation | Description |
| --- | --- | --- |
| [List Login History](actions/list-login-history.md) | read | Retrieves site login history from Files.com. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notification](actions/get-notification.md) | read | Finds a notification in Files.com by ID. |
| [List Notifications](actions/list-notifications.md) | read | Retrieves notifications from a Files.com site. |

### Permission

| Action | Operation | Description |
| --- | --- | --- |
| [List Permissions](actions/list-permissions.md) | read | Retrieves permission records from a Files.com site. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Finds a project in Files.com by ID. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from a Files.com site. |

### Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Requests](actions/list-requests.md) | read | Retrieves requests from a Files.com site. |
| [List Requests by Folder Path](actions/list-requests-by-folder-path.md) | read | Retrieves requests for a folder path from Files.com. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site](actions/get-site.md) | read | Retrieves current site settings from Files.com. |

### Site Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Usage](actions/get-site-usage.md) | read | Retrieves site usage data from Files.com. |

### Sync

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sync](actions/get-sync.md) | read | Finds a sync in Files.com by ID. |
| [List Syncs](actions/list-syncs.md) | read | Retrieves syncs from a Files.com site. |
| [Run Sync Now](actions/run-sync-now.md) | update | Manually runs a sync in Files.com. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Finds a user in Files.com by ID. |
| [List Users](actions/list-users.md) | read | Retrieves user accounts from a Files.com site. |

### User History

| Action | Operation | Description |
| --- | --- | --- |
| [List User History](actions/list-user-history.md) | read | Retrieves history for a user from Files.com. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Finds a workspace in Files.com by ID. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from a Files.com site. |

