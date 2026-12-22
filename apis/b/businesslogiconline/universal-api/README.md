# <img src="https://images.mindcloud.co/apps/icons/businesslogic-icon_1776087048466.png" alt="Businesslogic.online logo" width="28" height="28"> Businesslogic.online: Universal API

Access Businesslogic.online calculator metadata and execute calculator inputs through the public describe and execute API endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/businesslogiconline/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.businesslogic.online
- **Vendor API docs:** https://api.businesslogic.online/describe

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Describe Calculator](actions/describe-calculator.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/businesslogiconline/actions/describe-calculator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Calculator

| Action | Operation | Description |
| --- | --- | --- |
| [Describe Calculator](actions/describe-calculator.md) | read | Retrieves calculator input and output schemas from Businesslogic.online. |

### Calculator Execution

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Calculator](actions/execute-calculator.md) | create | Executes a calculator with input values in Businesslogic.online. |

