# <img src="https://images.mindcloud.co/apps/icons/mifiel_1775138943260.png" alt="Mifiel logo" width="28" height="28"> Mifiel: Universal API

Manage signature documents, signers, webhooks, and signed artifacts in Mifiel

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mifiel/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.mifiel.com
- **Vendor API docs:** https://docs.mifiel.com/en/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Webhooks](actions/list-webhooks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mifiel/actions/list-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a new document in Mifiel. |
| [Delete Document](actions/delete-document.md) | delete | Deletes a document from Mifiel. |
| [Download Signed PDF](actions/download-signed-pdf.md) | read | Retrieves a signed document PDF from Mifiel. |
| [Download XML](actions/download-xml.md) | read | Retrieves a signed document XML file from Mifiel. |
| [Download ZIP File](actions/download-zip-file.md) | read | Retrieves a signed document ZIP archive from Mifiel. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Mifiel. |

### Query

| Action | Operation | Description |
| --- | --- | --- |
| [Search Advanced Information](actions/search-advanced-information.md) | read | Searches advanced document information in Mifiel. |

### Stakeholder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Stakeholder](actions/create-stakeholder.md) | create | Creates a stakeholder for a document in Mifiel. |
| [Delete Stakeholder](actions/delete-stakeholder.md) | delete | Deletes a stakeholder from a document in Mifiel. |
| [Update Stakeholder](actions/update-stakeholder.md) | update | Updates a stakeholder for a document in Mifiel. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook endpoint in Mifiel. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook endpoint from Mifiel. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhook endpoint records from Mifiel. |

