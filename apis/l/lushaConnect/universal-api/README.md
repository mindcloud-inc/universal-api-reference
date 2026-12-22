# <img src="https://images.mindcloud.co/apps/icons/lusha-connect_1773950641601.png" alt="Lusha Connect logo" width="28" height="28"> Lusha Connect: Universal API

Search, enrich, and monitor contacts and companies with the official Lusha API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lushaConnect/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lusha.com
- **Vendor API docs:** https://docs.lusha.com/apis/openapi

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Usage](actions/get-account-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lushaConnect/actions/get-account-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Search Companies](actions/search-companies.md) | read | Finds companies in Lusha Connect by enrichment inputs. |
| [Search Prospecting Companies](actions/search-prospecting-companies.md) | read | Finds prospecting companies in Lusha Connect by filters. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in Lusha Connect by enrichment inputs. |
| [Search Prospecting Contacts](actions/search-prospecting-contacts.md) | read | Finds prospecting contacts in Lusha Connect by filters. |

### Service Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Usage](actions/get-account-usage.md) | read | Retrieves account usage statistics from Lusha Connect. |

