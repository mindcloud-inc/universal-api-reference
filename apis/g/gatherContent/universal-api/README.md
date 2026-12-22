# <img src="https://images.mindcloud.co/apps/icons/gathercontent-icon_1776100606435.png" alt="GatherContent logo" width="28" height="28"> GatherContent: Universal API

GatherContent is a content operations platform API for managing projects, items, templates, folders, files, and webhooks through REST endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gatherContent/latest
- **Category:** Website & App Building / CMS
- **Actions:** 42
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gathercontent.com
- **Vendor API docs:** https://docs.gathercontent.com/reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gatherContent/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (42)

### Component

| Action | Operation | Description |
| --- | --- | --- |
| [Create Component](actions/create-component.md) | create | Creates a new component in GatherContent. |
| [Delete Component](actions/delete-component.md) | delete | Deletes an existing component from GatherContent. |
| [Get Component](actions/get-component.md) | read | Retrieves a component from GatherContent. |
| [List Components](actions/list-components.md) | read | Lists components in a GatherContent project. |
| [Rename Component](actions/rename-component.md) | update | Renames an existing component in GatherContent. |
| [Update Component Fields](actions/update-component-fields.md) | update | Updates fields for an existing component in GatherContent. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Files](actions/delete-files.md) | delete | Deletes files from a GatherContent project. |
| [Get File](actions/get-file.md) | read | Retrieves a file from GatherContent. |
| [List Files](actions/list-files.md) | read | Lists files in a GatherContent project. |
| [Upload Files](actions/upload-files.md) | create | Uploads a file to a GatherContent project. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in GatherContent. |
| [List Folders](actions/list-folders.md) | read | Lists folders in a GatherContent project. |
| [Move Folder](actions/move-folder.md) | update | Moves an existing folder in GatherContent. |
| [Rename Folder](actions/rename-folder.md) | update | Renames an existing folder in GatherContent. |
| [Restore Folder](actions/restore-folder.md) | update | Restores a trashed folder in GatherContent. |
| [Trash Or Delete Folder](actions/trash-or-delete-folder.md) | delete | Trashes or permanently deletes a folder in GatherContent. |

### Folder Tree

| Action | Operation | Description |
| --- | --- | --- |
| [List Folder Tree](actions/list-folder-tree.md) | read | Lists folders in a GatherContent project tree. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Template To Item](actions/apply-template-to-item.md) | update | Applies a template to an item in GatherContent, replacing its fields. |
| [Create Item](actions/create-item.md) | create | Creates a new item in GatherContent. |
| [Disconnect Template From Item](actions/disconnect-template-from-item.md) | update | Disconnects an item from its template in GatherContent. |
| [Duplicate Item](actions/duplicate-item.md) | create | Duplicates an existing item in GatherContent. |
| [Get Item](actions/get-item.md) | read | Retrieves an item from GatherContent. |
| [List Items](actions/list-items.md) | read | Lists items in a GatherContent project. |
| [Move Item](actions/move-item.md) | update | Moves an existing item in GatherContent. |
| [Rename Item](actions/rename-item.md) | update | Renames an existing item in GatherContent. |
| [Update Item Content](actions/update-item-content.md) | update | Updates content for an existing item in GatherContent. |
| [Update Item Structure](actions/update-item-structure.md) | update | Updates the structure of an item in GatherContent. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read |  |

### Structure

| Action | Operation | Description |
| --- | --- | --- |
| [Alter Structure](actions/alter-structure.md) | update | Updates a structure in GatherContent and applies changes to items. |
| [Get Structure](actions/get-structure.md) | read | Retrieves a structure from GatherContent. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in GatherContent. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from GatherContent. |
| [Duplicate Template](actions/duplicate-template.md) | create | Duplicates an existing template in GatherContent. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from GatherContent. |
| [List Templates](actions/list-templates.md) | read | Lists templates in a GatherContent project. |
| [Rename Template](actions/rename-template.md) | update | Renames an existing template in GatherContent. |
| [Save Custom Structure As Template](actions/save-custom-structure-as-template.md) | create | Creates a template from an item's custom structure in GatherContent. |
| [Save Structure As Template](actions/save-structure-as-template.md) | create | Creates a template from a structure in GatherContent. |
| [Update Template Structure](actions/update-template-structure.md) | update | Updates the structure of a template in GatherContent. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read | Lists subscribed webhooks in a GatherContent project. |
| [Subscribe To Webhook Event](actions/subscribe-to-webhook-event.md) | create | Subscribes a webhook to an event in GatherContent. |

