# <img src="https://images.mindcloud.co/apps/icons/favicon_1776820425225.png" alt="Teletype App logo" width="28" height="28"> Teletype App: Universal API

Manage customer conversations, channels, operators, and project settings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/teletypeApp/latest
- **Category:** Communication / Team Messaging
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://teletype.app/
- **Vendor API docs:** https://teletype.app/help/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Project Details](actions/get-project-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/get-project-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Appeal Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Appeal Categories](actions/list-appeal-categories.md) | read | Retrieves appeal categories from Teletype App. |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List Channels](actions/list-channels.md) | read | Retrieves all channels from Teletype App. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [List Clients](actions/list-clients.md) | read | Retrieves all clients from Teletype App. |

### Dialog

| Action | Operation | Description |
| --- | --- | --- |
| [List Dialogs](actions/list-dialogs.md) | read | Retrieves all dialogs from Teletype App. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read | Retrieves all messages from Teletype App. |

### Message Template Catalog

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message Template Catalog](actions/get-message-template-catalog.md) | read | Retrieves the message template catalog from Teletype App. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Details](actions/get-project-details.md) | read | Retrieves project details from Teletype App. |

### Project Api Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project API Status](actions/get-project-api-status.md) | read | Retrieves project API status from Teletype App. |

### Project Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Balance](actions/get-project-balance.md) | read | Retrieves project balance from Teletype App. |

### Project Operator

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Operators](actions/get-project-operators.md) | read | Retrieves project operators from Teletype App. |

### Project Public Api Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Update Public API Settings](actions/update-public-api-settings.md) | update | Updates public API settings in Teletype App. |

### Project Tariff

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Tariff](actions/get-project-tariff.md) | read | Retrieves project tariff from Teletype App. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves all tags from Teletype App. |

### Template Directory

| Action | Operation | Description |
| --- | --- | --- |
| [List Template Directories](actions/list-template-directories.md) | read | Retrieves template directories from Teletype App. |

