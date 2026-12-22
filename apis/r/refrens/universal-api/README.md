# <img src="https://images.mindcloud.co/apps/icons/refrens-icon_1778179792123.png" alt="Refrens logo" width="28" height="28"> Refrens: Universal API

Refrens is an invoicing and business finance platform. Its API supports creating business entities, invoices, expenditures, invoice payments, and India e-invoice IRN generation.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/refrens/latest
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.refrens.com/
- **Vendor API docs:** https://www.refrens.com/api/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Token](actions/validate-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/refrens/actions/validate-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Token](actions/create-token.md) | create |  |
| [Validate Token](actions/validate-token.md) | read |  |

### Business

| Action | Operation | Description |
| --- | --- | --- |
| [Create Business](actions/create-business.md) | create |  |

### Expenditure

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expenditure](actions/create-expenditure.md) | create |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Invoice](actions/cancel-invoice.md) | update |  |
| [Create Invoice](actions/create-invoice.md) | create |  |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |

### Invoice Email

| Action | Operation | Description |
| --- | --- | --- |
| [Send Invoice Email](actions/send-invoice-email.md) | create |  |

### Invoice Irn

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Invoice IRN](actions/generate-invoice-irn.md) | create |  |

### Invoice Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Invoice Payment](actions/add-invoice-payment.md) | create |  |
| [List Invoice Payments](actions/list-invoice-payments.md) | read |  |

