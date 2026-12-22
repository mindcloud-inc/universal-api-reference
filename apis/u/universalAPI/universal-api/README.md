# <img src="https://images.mindcloud.co/apps/icons/universal-api_1776802635527.png" alt="Universal API logo" width="28" height="28"> Universal API: Universal API

Universal API (UAPI) provides a unified API layer for platform, HRIS, asset management, MDM, shipment, distributor, ATS, consumer, webhook, and connection resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/universalAPI/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://universalapi.io
- **Vendor API docs:** https://docs.universalapi.io/reference/introduction-2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Consumers](actions/list-consumers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/universalAPI/actions/list-consumers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | create | Authenticates with Universal API and retrieves an access token. |

### Am Order

| Action | Operation | Description |
| --- | --- | --- |
| [List AM Orders](actions/list-am-orders.md) | read | Retrieves asset management orders from Universal API. |

### Apn Certificate

| Action | Operation | Description |
| --- | --- | --- |
| [Get APN Certificate](actions/get-apn-certificate.md) | read | Retrieves an APN certificate from Universal API. |

### Budgets

| Action | Operation | Description |
| --- | --- | --- |
| [List Budgets](actions/list-budgets.md) | read | Retrieves a list of budgets from Universal API. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Get Connection](actions/get-connection.md) | read | Retrieves a connection from Universal API. |
| [List Connections](actions/list-connections.md) | read | Retrieves a list of connections from Universal API. |

### Consumer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Consumer](actions/create-consumer.md) | create | Creates a new consumer in Universal API. |
| [Delete Consumer](actions/delete-consumer.md) | delete | Deletes an existing consumer from Universal API. |
| [Get Consumer](actions/get-consumer.md) | read | Retrieves a consumer from Universal API. |
| [List Consumers](actions/list-consumers.md) | read | Retrieves a list of consumers from Universal API. |

### Device App

| Action | Operation | Description |
| --- | --- | --- |
| [List Device Apps](actions/list-device-apps.md) | read | Retrieves apps for a device from Universal API. |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Disable Lost Mode](actions/disable-lost-mode.md) | update | Disables lost mode for a device in Universal API. |
| [Enable Lost Mode](actions/enable-lost-mode.md) | update | Enables lost mode for a device in Universal API. |
| [List Devices](actions/list-devices.md) | read | Retrieves a list of devices from Universal API. |
| [Lock Device](actions/lock-device.md) | update | Locks an existing device in Universal API. |

### Distributor Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Distributor Order](actions/create-distributor-order.md) | create | Creates a new distributor order in Universal API. |
| [Get Distributor Order](actions/get-distributor-order.md) | read | Retrieves a distributor order from Universal API. |
| [List Distributor Orders](actions/list-distributor-orders.md) | read | Retrieves distributor orders from Universal API. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get HRIS Employee](actions/get-hris-employee.md) | read | Retrieves an HRIS employee from Universal API. |
| [List AM Employees](actions/list-am-employees.md) | read | Retrieves asset management employees from Universal API. |
| [List HRIS Employees](actions/list-hris-employees.md) | read | Retrieves HRIS employees from Universal API. |

### Equipment Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Equipment Items](actions/list-equipment-items.md) | read | Retrieves equipment items from Universal API. |

### Login

| Action | Operation | Description |
| --- | --- | --- |
| [SSO Login](actions/sso-login.md) | read | Retrieves an SSO login URL from Universal API. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Universal API. |
| [List Products](actions/list-products.md) | read | Retrieves a list of products from Universal API. |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [Track Shipment](actions/track-shipment.md) | read | Retrieves tracking statuses for a shipment from Universal API. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get SSO Profile](actions/get-sso-profile.md) | read | Retrieves an SSO profile from Universal API. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Universal API. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Universal API. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves a list of webhooks from Universal API. |

