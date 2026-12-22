# <img src="https://images.mindcloud.co/apps/icons/images-10_1775824413746.png" alt="Biyo POS logo" width="28" height="28"> Biyo POS: Universal API

Biyo POS is a point-of-sale platform with an API-key-based dashboard integration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/biyoPOS/latest
- **Category:** Commerce
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://biyopos.com/
- **Vendor API docs:** https://biyopos.com/encyclopedia/api-application-programming-interface/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Categories](actions/list-categories.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/biyoPOS/actions/list-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves category records from Biyo POS. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read | Retrieves customer records from Biyo POS. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List Orders](actions/list-orders.md) | read | Retrieves order records from Biyo POS. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves product records from Biyo POS. |

