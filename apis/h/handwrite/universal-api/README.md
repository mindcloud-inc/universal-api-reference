# <img src="https://images.mindcloud.co/apps/icons/unnamed-12_1774876626218.png" alt="Handwrite logo" width="28" height="28"> Handwrite: Universal API

Handwrite lets you automate handwritten letters by listing available handwriting and stationery options, sending letters, and checking order status through the Handwrite REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/handwrite/latest
- **Category:** Marketing
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.handwrite.io/
- **Vendor API docs:** https://documentation.handwrite.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Handwritings](actions/list-handwritings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/handwrite/actions/list-handwritings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Handwriting

| Action | Operation | Description |
| --- | --- | --- |
| [List Handwritings](actions/list-handwritings.md) | read | Retrieves handwritings from Handwrite. |

### Letter

| Action | Operation | Description |
| --- | --- | --- |
| [Send Letter](actions/send-letter.md) | create | Sends a handwritten letter through Handwrite. |

### Letter Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Send Batch Letters](actions/send-batch-letters.md) | create | Sends batch letters through Handwrite. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Handwrite. |

### Stationery

| Action | Operation | Description |
| --- | --- | --- |
| [List Stationery](actions/list-stationery.md) | read | Retrieves stationery from Handwrite. |

