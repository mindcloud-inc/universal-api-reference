# <img src="https://images.mindcloud.co/apps/icons/doc-droid_1774986889415.png" alt="DocDroid logo" width="28" height="28"> DocDroid: Universal API

Upload, share, manage, analyze, and subscribe to document webhooks in DocDroid.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/docDroid/latest
- **Category:** Content & Files / Storage
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.docdroid.com/
- **Vendor API docs:** https://www.docdroid.com/apidocs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List My Documents](actions/list-my-documents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docDroid/actions/list-my-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (9)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Document](actions/delete-document.md) | delete | Deletes an existing document from DocDroid. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from DocDroid by ID. |
| [List My Documents](actions/list-my-documents.md) | read | Retrieves your uploaded documents from DocDroid. |
| [Update Document](actions/update-document.md) | update | Updates an existing document in DocDroid. |
| [Upload Document](actions/upload-document.md) | create | Uploads a new document to DocDroid. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in DocDroid. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from DocDroid. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from DocDroid by ID. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves your configured webhooks from DocDroid. |

