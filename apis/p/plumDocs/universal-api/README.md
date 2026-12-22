# <img src="https://images.mindcloud.co/apps/icons/plum-docs_1774904487915.png" alt="PlumDocs logo" width="28" height="28"> PlumDocs: Universal API

Generate and manage documents from Google Docs templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/plumDocs/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://plumdocs.com/
- **Vendor API docs:** https://plumdocs.com/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User](actions/get-authenticated-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/plumDocs/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Document](actions/generate-document.md) | create | Generates a document from a PlumDocs workflow. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read | Retrieves authenticated user details from PlumDocs. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Fields](actions/get-workflow-fields.md) | read | Retrieves workflow field definitions from PlumDocs. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflows](actions/list-workflows.md) | read | Retrieves a list of workflows from PlumDocs. |

