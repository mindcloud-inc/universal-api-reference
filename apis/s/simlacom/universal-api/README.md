# <img src="https://images.mindcloud.co/apps/icons/6256d5a617e5c087310d0e9e-icon-simla_1775075306950.png" alt="Simla.com logo" width="28" height="28"> Simla.com: Universal API

Omnichannel AI-powered CRM platform to automate communications, track team performance, and manage your customer database.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/simlacom/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.simla.com/
- **Vendor API docs:** https://docs.simla.com/Developers/API/APIVersions/APIv5

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current API Credentials](actions/get-current-api-credentials.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simlacom/actions/get-current-api-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Api Credentials

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current API Credentials](actions/get-current-api-credentials.md) | read | Retrieves current API access details from Simla.com. |

### Cost Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Cost Groups](actions/list-cost-groups.md) | read | Retrieves cost group records from Simla.com. |

### Cost Items

| Action | Operation | Description |
| --- | --- | --- |
| [List Cost Items](actions/list-cost-items.md) | read | Retrieves cost item records from Simla.com. |

### Countries

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves available country codes from Simla.com. |

### Couriers

| Action | Operation | Description |
| --- | --- | --- |
| [List Couriers](actions/list-couriers.md) | read | Retrieves courier reference records from Simla.com. |

### Currencies

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read | Retrieves currency reference records from Simla.com. |

### Delivery Services

| Action | Operation | Description |
| --- | --- | --- |
| [List Delivery Services](actions/list-delivery-services.md) | read | Retrieves delivery service records from Simla.com. |

### Delivery Types

| Action | Operation | Description |
| --- | --- | --- |
| [List Delivery Types](actions/list-delivery-types.md) | read | Retrieves delivery type records from Simla.com. |

### Legal Entities

| Action | Operation | Description |
| --- | --- | --- |
| [List Legal Entities](actions/list-legal-entities.md) | read | Retrieves legal entity records from Simla.com. |

### Order Methods

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Methods](actions/list-order-methods.md) | read | Retrieves order method records from Simla.com. |

### Order Types

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Types](actions/list-order-types.md) | read | Retrieves order type records from Simla.com. |

### Payment Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Statuses](actions/list-payment-statuses.md) | read | Retrieves payment status records from Simla.com. |

### Payment Types

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Types](actions/list-payment-types.md) | read | Retrieves payment type records from Simla.com. |

### Price Types

| Action | Operation | Description |
| --- | --- | --- |
| [List Price Types](actions/list-price-types.md) | read | Retrieves price type records from Simla.com. |

### Product Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Statuses](actions/list-product-statuses.md) | read | Retrieves order item statuses from Simla.com. |

### Sites

| Action | Operation | Description |
| --- | --- | --- |
| [List Sites](actions/list-sites.md) | read | Retrieves site reference records from Simla.com. |

### Status Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Status Groups](actions/list-status-groups.md) | read | Retrieves order status groups from Simla.com. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Statuses](actions/list-statuses.md) | read | Retrieves order status records from Simla.com. |

### Stores

| Action | Operation | Description |
| --- | --- | --- |
| [List Stores](actions/list-stores.md) | read | Retrieves warehouse reference records from Simla.com. |

### Units

| Action | Operation | Description |
| --- | --- | --- |
| [List Units](actions/list-units.md) | read | Retrieves unit reference records from Simla.com. |

