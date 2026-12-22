# <img src="https://images.mindcloud.co/apps/icons/salescamp_1775060326520.png" alt="Salescamp logo" width="28" height="28"> Salescamp: Universal API

Manage contacts, deals, and sales activity in Salescamp

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/salescamp/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.salescamp.app/
- **Vendor API docs:** https://developer.salescamp.app/reference/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Collections](actions/list-collections.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salescamp/actions/list-collections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Add Activity to Item](actions/add-activity-to-item.md) | create |  |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [List Collections](actions/list-collections.md) | read |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create |  |
| [Get Company](actions/get-company.md) | read |  |
| [Update Company](actions/update-company.md) | update |  |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create |  |
| [Get Deal](actions/get-deal.md) | read |  |
| [Update Deal](actions/update-deal.md) | update |  |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create |  |
| [Get Item](actions/get-item.md) | read |  |
| [Update Item](actions/update-item.md) | update |  |

