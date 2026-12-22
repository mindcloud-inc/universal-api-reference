# <img src="https://images.mindcloud.co/apps/icons/trustmary_1773937356062.png" alt="Trustmary logo" width="28" height="28"> Trustmary: Universal API

Trustmary Integration API for contacts, surveys, reviews, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/trustmary/latest
- **Category:** Marketing
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://trustmary.com
- **Vendor API docs:** https://help.trustmary.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test API Key](actions/test-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trustmary/actions/test-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Api Test Result

| Action | Operation | Description |
| --- | --- | --- |
| [Test API Key](actions/test-api-key.md) | read | Retrieves API key test results from Trustmary. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Contact](actions/create-or-update-contact.md) | create | Finds a contact by email in Trustmary, or creates one if missing. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Trustmary. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Trustmary. |

### Contact List

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Lists](actions/list-contact-lists.md) | read | Retrieves contact lists from Trustmary. |

### Embed

| Action | Operation | Description |
| --- | --- | --- |
| [List Embeds](actions/list-embeds.md) | read | Retrieves embeds from Trustmary. |

### Experiment

| Action | Operation | Description |
| --- | --- | --- |
| [List Experiments](actions/list-experiments.md) | read | Retrieves experiments from Trustmary. |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey Information](actions/get-survey-information.md) | read | Retrieves survey details from Trustmary. |
| [List Surveys](actions/list-surveys.md) | read | Retrieves surveys from Trustmary. |

### Survey Response

| Action | Operation | Description |
| --- | --- | --- |
| [List Survey Responses](actions/list-survey-responses.md) | read | Retrieves responses for a survey from Trustmary. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Trustmary. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Trustmary. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Trustmary. |

### Webhook Example

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Example Payload](actions/get-webhook-example-payload.md) | read | Retrieves example webhook payloads from Trustmary. |

### Widget

| Action | Operation | Description |
| --- | --- | --- |
| [List Widgets](actions/list-widgets.md) | read | Retrieves widgets from Trustmary. |

