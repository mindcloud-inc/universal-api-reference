# <img src="https://images.mindcloud.co/apps/icons/b2b-bigcommerce_1753305366940.png" alt="BigCommerce (B2B) logo" width="28" height="28"> BigCommerce (B2B): Universal API

BigCommerce (B2B) through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bigCommerceB2B/latest
- **Category:** Commerce
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://developer.bigcommerce.com/b2b-edition
- **Vendor API docs:** https://developer.bigcommerce.com/b2b-edition/apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get invoices](actions/get-invoices.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigCommerceB2B/actions/get-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Companies](actions/get-all-companies.md) | read |  |
| [Get Company](actions/get-company.md) | read |  |
| [Get Company Credit](actions/get-company-credit.md) | read |  |
| [Get Company Payment Methods](actions/get-company-payment-methods.md) | update |  |
| [Get Company Payment Terms](actions/get-company-payment-terms.md) | update |  |
| [Update Company](actions/update-company.md) | update |  |
| [Update Company Credit](actions/update-company-credit.md) | update |  |
| [Update Company Payment Methods](actions/update-company-payment-methods.md) | update |  |
| [Update Company Payment Terms](actions/update-company-payment-terms.md) | update |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create |  |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [Get invoices](actions/get-invoices.md) | read |  |
| [Update Invoice](actions/update-invoice.md) | create |  |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read |  |

