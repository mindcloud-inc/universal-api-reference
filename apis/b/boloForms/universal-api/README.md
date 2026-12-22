# <img src="https://images.mindcloud.co/apps/icons/boloforms_1774637533129.png" alt="BoloForms logo" width="28" height="28"> BoloForms: Universal API

Send, sign, and track documents with BoloSign by BoloForms using an API key plus workspace-scoped requests.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/boloForms/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.boloforms.com/
- **Vendor API docs:** https://developer.boloforms.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Documents](actions/list-documents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boloForms/actions/list-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from BoloForms. |

### Form Response

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Responses](actions/get-form-responses.md) | read | Retrieves responses from a BoloForms form. |

### Signature Request

| Action | Operation | Description |
| --- | --- | --- |
| [Send Template For Signing](actions/send-template-for-signing.md) | create | Sends a BoloForms template for signing. |

### Template Respondent

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template Respondents](actions/get-template-respondents.md) | read | Retrieves respondents for a BoloForms template. |

