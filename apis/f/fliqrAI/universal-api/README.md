# <img src="https://images.mindcloud.co/apps/icons/1716795693-fliqr-ai-qornhlvock8xelta7uzn4odfico9o2pj6q1s3xi45c_1776715430123.png" alt="Fliqr AI logo" width="28" height="28"> Fliqr AI: Universal API

Manage Fliqr contacts, flows, tags, pipelines, and ecommerce

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fliqrAI/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fliqr.ai/
- **Vendor API docs:** https://docs.fliqr.ai/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Business Account Details](actions/get-business-account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fliqrAI/actions/get-business-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Admin

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Admins](actions/list-account-admins.md) | read | Retrieves account admins from Fliqr AI. |

### Bot Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bot Field Value](actions/get-bot-field-value.md) | read |  |
| [Set Bot Field Value](actions/set-bot-field-value.md) | update |  |

### Business Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Business Account Details](actions/get-business-account-details.md) | read | Retrieves business account details from Fliqr AI. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Fliqr AI. |
| [Find Contacts By Custom Field](actions/find-contacts-by-custom-field.md) | read |  |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Fliqr AI. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account Custom Field](actions/create-account-custom-field.md) | create |  |
| [Get Account Custom Field](actions/get-account-custom-field.md) | read |  |
| [List Account Custom Fields](actions/list-account-custom-fields.md) | read |  |
| [List Contact Custom Fields](actions/list-contact-custom-fields.md) | read |  |
| [Set Contact Custom Field](actions/set-contact-custom-field.md) | update |  |

### Flow

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Flows](actions/list-account-flows.md) | read | Retrieves account flows from Fliqr AI. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Flow To Contact](actions/send-flow-to-contact.md) | create | Sends a flow to a contact in Fliqr AI. |
| [Send Text Message To Contact](actions/send-text-message-to-contact.md) | create | Sends a text message to a contact in Fliqr AI. |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from Fliqr AI. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tag To Contact](actions/add-tag-to-contact.md) | create | Creates a tag assignment for a contact in Fliqr AI. |
| [Create Account Tag](actions/create-account-tag.md) | create | Creates a new account tag in Fliqr AI. |
| [Find Account Tag By Name](actions/find-account-tag-by-name.md) | read | Finds an account tag in Fliqr AI by name. |
| [Get Account Tag](actions/get-account-tag.md) | read | Retrieves an account tag from Fliqr AI. |
| [List Account Tags](actions/list-account-tags.md) | read | Retrieves account tags from Fliqr AI. |
| [List Contact Tags](actions/list-contact-tags.md) | read | Retrieves contact tags from Fliqr AI. |
| [Remove Tag From Contact](actions/remove-tag-from-contact.md) | delete | Deletes a tag assignment from a contact in Fliqr AI. |

