# <img src="https://images.mindcloud.co/apps/icons/frameio-v4_1773431215684.png" alt="Frame.io v4 logo" width="28" height="28"> Frame.io v4: Universal API

Review, share, and manage media projects and files

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/frameioV4/latest
- **Category:** Content & Files / Storage
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://frame.io/
- **Vendor API docs:** https://next.developer.frame.io/platform/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Details](actions/get-user-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frameioV4/actions/get-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from Frame.io v4. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in Frame.io v4. |
| [Get Comment](actions/get-comment.md) | read | Retrieves a comment from Frame.io v4. |
| [List Comments](actions/list-comments.md) | read | Retrieves comments for a file in Frame.io v4. |
| [Update Comment](actions/update-comment.md) | update | Updates an existing comment in Frame.io v4. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Copy File](actions/copy-file.md) | create | Copies a file in Frame.io v4. |
| [Create File Local Upload](actions/create-file-local-upload.md) | create | Creates a new file via local upload in Frame.io v4. |
| [Create File Remote Upload](actions/create-file-remote-upload.md) | create | Creates a new file via remote upload in Frame.io v4. |
| [Get File](actions/get-file.md) | read | Retrieves a file from Frame.io v4. |
| [Get File Upload Status](actions/get-file-upload-status.md) | read | Retrieves file upload status from Frame.io v4. |
| [Import File](actions/import-file.md) | create | Imports a file into Frame.io v4. |
| [List Files](actions/list-files.md) | read | Retrieves files from a folder in Frame.io v4. |
| [Move File](actions/move-file.md) | update | Moves a file in Frame.io v4. |
| [Update File](actions/update-file.md) | update | Updates an existing file in Frame.io v4. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Folder](actions/copy-folder.md) | create | Copies a folder in Frame.io v4. |
| [Create Folder](actions/create-folder.md) | create | Creates a new subfolder in Frame.io v4. |
| [Get Folder](actions/get-folder.md) | read | Retrieves a folder from Frame.io v4. |
| [List Folder Children](actions/list-folder-children.md) | read | Retrieves child items for a folder in Frame.io v4. |
| [List Folders](actions/list-folders.md) | read | Retrieves subfolders from a folder in Frame.io v4. |
| [Move Folder](actions/move-folder.md) | update | Moves a folder in Frame.io v4. |
| [Update Folder](actions/update-folder.md) | update | Updates an existing folder in Frame.io v4. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Frame.io v4. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Frame.io v4. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from a workspace in Frame.io v4. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Frame.io v4. |

### Share

| Action | Operation | Description |
| --- | --- | --- |
| [Create Share](actions/create-share.md) | create | Creates a new share in Frame.io v4. |
| [Get Share](actions/get-share.md) | read | Retrieves a share from Frame.io v4. |
| [List Shares](actions/list-shares.md) | read | Retrieves shares for a project in Frame.io v4. |
| [Update Share](actions/update-share.md) | update | Updates an existing share in Frame.io v4. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Details](actions/get-user-details.md) | read | Retrieves the current user from Frame.io v4. |

### Version Stack

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Version Stack](actions/copy-version-stack.md) | create | Copies a version stack in Frame.io v4. |
| [Create Version Stack](actions/create-version-stack.md) | create | Creates a new version stack in Frame.io v4. |
| [Get Version Stack](actions/get-version-stack.md) | read | Retrieves a version stack from Frame.io v4. |
| [List Version Stack Children](actions/list-version-stack-children.md) | read | Retrieves child items for a version stack in Frame.io v4. |
| [List Version Stacks](actions/list-version-stacks.md) | read | Retrieves version stacks from a folder in Frame.io v4. |
| [Move Version Stack](actions/move-version-stack.md) | update | Moves a version stack in Frame.io v4. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create | Creates a new workspace in Frame.io v4. |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Frame.io v4. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from an account in Frame.io v4. |
| [Update Workspace](actions/update-workspace.md) | update | Updates an existing workspace in Frame.io v4. |

