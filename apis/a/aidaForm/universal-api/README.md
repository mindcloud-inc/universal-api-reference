# <img src="https://images.mindcloud.co/apps/icons/image-2842-vectorized_1777479741230.png" alt="AidaForm logo" width="28" height="28"> AidaForm: Universal API

Create forms, collect responses, and accept online payments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aidaForm/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://aidaform.com
- **Vendor API docs:** https://app.swaggerhub.com/apis/aidaform/AidaForm/1.0.1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Forms](actions/list-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aidaForm/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from your AidaForm account. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [List Responses](actions/list-responses.md) | read | Retrieves form responses from AidaForm by form ID. |

