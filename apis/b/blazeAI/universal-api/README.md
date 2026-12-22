# <img src="https://images.mindcloud.co/apps/icons/blaze-ai_1775235135127.png" alt="Blaze AI logo" width="28" height="28"> Blaze AI: Universal API

Connect to Blaze AI workspaces and manage docs, folders, handbooks, properties, subscriptions, imports, groups, users, and brand voices through the official Blaze API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/blazeAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.blaze.ai
- **Vendor API docs:** https://api.blaze.ai/api/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blazeAI/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Add Doc Property](actions/add-doc-property.md) | create | Creates a document property in Blaze AI. |
| [Create Workspace Property](actions/create-workspace-property.md) | create | Creates a workspace property in Blaze AI. |
| [Delete Workspace Property](actions/delete-workspace-property.md) | delete | Deletes an existing workspace property from Blaze AI. |
| [List Doc Properties](actions/list-doc-properties.md) | read | Retrieves document properties from Blaze AI. |
| [List Workspace Properties](actions/list-workspace-properties.md) | read | Retrieves workspace properties from Blaze AI. |
| [Remove Doc Property](actions/remove-doc-property.md) | delete | Deletes an existing document property from Blaze AI. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Doc](actions/generate-doc.md) | create | Creates an AI-generated document in Blaze AI. |
| [Get Doc](actions/get-doc.md) | read | Retrieves a document from Blaze AI. |
| [List Docs](actions/list-docs.md) | read | Retrieves documents from a Blaze AI workspace. |
| [Update Doc](actions/update-doc.md) | update | Updates an existing document in Blaze AI. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Move Files](actions/move-files.md) | update | Moves files between folders in Blaze AI. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Blaze AI. |
| [Get Folder](actions/get-folder.md) | read | Retrieves a folder from Blaze AI. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from a Blaze AI workspace. |
| [Update Folder](actions/update-folder.md) | update | Updates an existing folder in Blaze AI. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Groups](actions/list-groups.md) | read | Retrieves workspace groups from Blaze AI. |

### Import Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Import](actions/get-import.md) | read | Retrieves a document import from Blaze AI. |
| [Import Doc](actions/import-doc.md) | create | Creates a document import in Blaze AI. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Add Handbook Item](actions/add-handbook-item.md) | create | Creates a handbook item in Blaze AI. |
| [Delete Handbook Item](actions/delete-handbook-item.md) | delete | Deletes an existing handbook item from Blaze AI. |
| [List Handbook Items](actions/list-handbook-items.md) | read | Retrieves handbook items from Blaze AI. |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [Add Doc Access](actions/add-doc-access.md) | create | Creates a document access in Blaze AI. |
| [List Doc Accesses](actions/list-doc-accesses.md) | read | Retrieves document accesses from Blaze AI. |
| [Remove Doc Access](actions/remove-doc-access.md) | delete | Deletes an existing document access from Blaze AI. |
| [Update Doc Access](actions/update-doc-access.md) | update | Updates an existing document access in Blaze AI. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Published Doc Subscription](actions/create-published-doc-subscription.md) | create | Creates a published document subscription in Blaze AI. |
| [Delete Published Doc Subscription](actions/delete-published-doc-subscription.md) | delete | Deletes an existing published document subscription from Blaze AI. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Published Docs Polling Test](actions/get-published-docs-polling-test.md) | read | Retrieves published document polling test data from Blaze AI. |
| [List Brand Voices](actions/list-brand-voices.md) | read | Retrieves brand voices from Blaze AI. |
| [List Handbooks](actions/list-handbooks.md) | read | Retrieves available handbooks from Blaze AI. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Users](actions/list-group-users.md) | read | Retrieves users from a Blaze AI group. |
| [List Users](actions/list-users.md) | read | Retrieves users from a Blaze AI workspace. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves available workspaces from Blaze AI. |

