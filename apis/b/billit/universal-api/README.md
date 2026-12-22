# <img src="https://images.mindcloud.co/apps/icons/billit_1773938218942.png" alt="Billit logo" width="28" height="28"> Billit: Universal API

Create and manage Billit accounting data with PartyID plus API key authentication for sandbox testing.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/billit/latest
- **Category:** Commerce / Accounting
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.billit.be
- **Vendor API docs:** https://docs.billit.be/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Information](actions/get-account-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billit/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Account Information

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Information](actions/get-account-information.md) | read | Retrieves account information for the authenticated Billit user. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Order](actions/delete-order.md) | delete | Deletes an existing order from Billit. |
| [Get Order](actions/get-order.md) | read | Retrieves a Billit order by ID. |
| [List Orders](actions/list-orders.md) | read | Retrieves Billit orders for the authenticated company. |
| [Update Order Export Status](actions/update-order-export-status.md) | update | Updates a Billit order's export status and internal note. |

### Party

| Action | Operation | Description |
| --- | --- | --- |
| [Create Party](actions/create-party.md) | create | Creates a new party in Billit. |
| [Get Party](actions/get-party.md) | read | Retrieves a Billit party by ID. |
| [List Parties](actions/list-parties.md) | read | Retrieves Billit parties for the authenticated company. |
| [Update Party](actions/update-party.md) | update | Updates an existing party in Billit. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a Billit product by ID. |
| [List Products](actions/list-products.md) | read | Retrieves Billit products for the authenticated company. |

### Sales Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Invoice](actions/create-sales-invoice.md) | create | Creates a sales invoice in Billit. |

### Sequence

| Action | Operation | Description |
| --- | --- | --- |
| [Get Next Invoice Sequence](actions/get-next-invoice-sequence.md) | read | Retrieves the next Billit invoice sequence preview. |

