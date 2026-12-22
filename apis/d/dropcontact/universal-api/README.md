# <img src="https://images.mindcloud.co/apps/icons/dropcontact_1774025127238.png" alt="Dropcontact logo" width="28" height="28"> Dropcontact: Universal API

Dropcontact integration for contact enrichment and webhook subscription management using API key authentication.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dropcontact/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dropcontact.com/
- **Vendor API docs:** https://developer.dropcontact.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits Left](actions/get-credits-left.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dropcontact/actions/get-credits-left/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Contacts](actions/enrich-contacts.md) | create | Creates a contact enrichment request in Dropcontact. |
| [Get Credits Left](actions/get-credits-left.md) | read | Retrieves remaining credits from Dropcontact. |
| [Get Enrichment Request](actions/get-enrichment-request.md) | read | Retrieves contact enrichment results from Dropcontact. |

