# <img src="https://images.mindcloud.co/apps/icons/bikaai_1776802603651.png" alt="Bika.ai logo" width="28" height="28"> Bika.ai: Universal API

Bika.ai is an AI workflow automation and database platform for spaces, databases, records, attachments, automations, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bikaai/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bika.ai/
- **Vendor API docs:** https://bika.ai/help/guide/developer/openapi

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get System Meta](actions/get-system-meta.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bikaai/actions/get-system-meta/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Attachment](actions/upload-attachment.md) | create | Uploads an attachment to Bika.ai. |

### Automation Trigger

| Action | Operation | Description |
| --- | --- | --- |
| [List Automation Triggers](actions/list-automation-triggers.md) | read |  |

### Database Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database Record](actions/create-database-record.md) | create | Creates a database record in Bika.ai. |
| [Delete Database Record](actions/delete-database-record.md) | delete | Deletes a database record from Bika.ai. |
| [List Database Records](actions/list-database-records.md) | read | Retrieves database records from Bika.ai. |
| [Update Database Record](actions/update-database-record.md) | update | Updates a database record in Bika.ai. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [List Space Nodes](actions/list-space-nodes.md) | read | Retrieves nodes from a Bika.ai space. |

### Outbound Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Register Outbound Webhook](actions/register-outbound-webhook.md) | create | Creates an outbound webhook in Bika.ai. |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [List Spaces](actions/list-spaces.md) | read | Retrieves spaces from Bika.ai. |

### System Meta

| Action | Operation | Description |
| --- | --- | --- |
| [Get System Meta](actions/get-system-meta.md) | read | Retrieves system metadata from Bika.ai. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Embed Links](actions/list-embed-links.md) | read | Retrieves embed links from a Bika.ai space. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read | Retrieves your Bika.ai user profile. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [List Outbound Webhooks](actions/list-outbound-webhooks.md) | read | Retrieves outbound webhooks from a Bika.ai space. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Space](actions/get-space.md) | read | Retrieves a space from Bika.ai. |

