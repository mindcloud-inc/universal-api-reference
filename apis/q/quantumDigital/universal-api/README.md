# <img src="https://images.mindcloud.co/apps/icons/quantum-digital-icon_1782394247494.png" alt="Quantum Digital logo" width="28" height="28"> Quantum Digital: Universal API

Create direct mail and print orders

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/quantumDigital/latest
- **Category:** Marketing / Advertising
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://quantumdigital.com
- **Vendor API docs:** https://developer.quantumdigital.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Orders](actions/list-orders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Check Dashboard Access](actions/check-dashboard-access.md) | read |  |
| [Get Account Extra Data](actions/get-account-extra-data.md) | read |  |
| [Sign Up](actions/sign-up.md) | create |  |
| [Update API Account Mode](actions/update-api-account-mode.md) | update |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [List User Designs](actions/list-user-designs.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read |  |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [List User Lists](actions/list-user-lists.md) | read |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Provinces](actions/list-provinces.md) | read |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List Orders](actions/list-orders.md) | read |  |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Method](actions/create-payment-method.md) | create |  |
| [Delete Payment Method](actions/delete-payment-method.md) | delete |  |
| [List Payment Methods](actions/list-payment-methods.md) | read |  |
| [Update Payment Method](actions/update-payment-method.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Update Login Email](actions/update-login-email.md) | update |  |
| [Update Password](actions/update-password.md) | update |  |

