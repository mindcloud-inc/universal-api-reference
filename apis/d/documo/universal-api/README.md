# <img src="https://images.mindcloud.co/apps/icons/documo_1774380663931.png" alt="Documo logo" width="28" height="28"> Documo: Universal API

Send faxes and manage Documo contacts, webhooks, and metadata

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/documo/latest
- **Category:** Support / Contact Center
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.documo.com/
- **Vendor API docs:** https://docs.documo.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documo/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Key](actions/create-api-key.md) | create | Creates a new API key in Documo. |
| [List API Keys](actions/list-api-keys.md) | read | Retrieves API key records from Documo. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Documo. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Documo. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contact records from your Documo account. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Documo. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Custom Field](actions/archive-custom-field.md) | update | Archives an existing custom field in Documo. |
| [Create Custom Field](actions/create-custom-field.md) | create | Creates a new custom field in Documo. |
| [Delete Custom Field](actions/delete-custom-field.md) | delete | Deletes an existing custom field from Documo. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom field records from Documo. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File](actions/upload-file.md) | create | Uploads a new file to Documo. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Documo. |
| [Get Folder Info](actions/get-folder-info.md) | read | Retrieves folder details and counts from Documo. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Send Fax](actions/send-fax.md) | create | Creates a new fax message in Documo. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Fax Number](actions/validate-fax-number.md) | read | Validates a fax number in Documo. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Documo. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Documo. |
| [List Tags](actions/list-tags.md) | read | Retrieves available tag records from Documo. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Cover Pages](actions/list-cover-pages.md) | read | Retrieves cover page templates from Documo. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves current user details from Documo. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Documo. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Documo. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhook endpoint records from Documo. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Documo. |

