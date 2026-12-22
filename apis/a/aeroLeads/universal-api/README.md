# <img src="https://images.mindcloud.co/apps/icons/aero-leads_1775138869264.png" alt="AeroLeads logo" width="28" height="28"> AeroLeads: Universal API

AeroLeads is a B2B lead generation platform used to find business contact details and export prospects to CRM tools.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aeroLeads/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://aeroleads.com
- **Vendor API docs:** https://aeroleads.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company Email](actions/get-company-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aeroLeads/actions/get-company-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "firstName": "John",
    "lastName": "Doe",
    "company": "Acme Inc"
  }
}'
```

## Actions (2)

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Email](actions/get-company-email.md) | read |  |
| [Get LinkedIn Details](actions/get-linked-in-details.md) | read |  |

