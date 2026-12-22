# <img src="https://images.mindcloud.co/apps/icons/e-cibolt_1794871522229.png" alt="ECI Bolt logo" width="28" height="28"> ECI Bolt: Universal API

Manage jobs, work orders, schedules, and customers in ECI Bolt

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eCIBolt/latest
- **Category:** Support / Field Service
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ecisolutions.com/products/bolt-trade-contractor-software/
- **Vendor API docs:** https://app.bolttech.net/api-docs/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Stages](actions/list-stages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCIBolt/actions/list-stages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Community

| Action | Operation | Description |
| --- | --- | --- |
| [Get Community](actions/get-community.md) | read |  |
| [List Communities](actions/list-communities.md) | read |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |
| [Get Customer](actions/get-customer.md) | read |  |
| [List Customers](actions/list-customers.md) | read |  |
| [Update Customer](actions/update-customer.md) | update |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Job Events](actions/list-job-events.md) | read |  |
| [List Work Order Events](actions/list-work-order-events.md) | read |  |

### Event Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Event Token](actions/get-job-event-token.md) | read |  |
| [Get Work Order Event Token](actions/get-work-order-event-token.md) | read |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create |  |
| [Get Job](actions/get-job.md) | read |  |
| [List Jobs](actions/list-jobs.md) | read |  |
| [Update Job](actions/update-job.md) | update |  |

### Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List Stages](actions/list-stages.md) | read |  |

### Work Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Work Order](actions/create-work-order.md) | create |  |
| [Get Work Order](actions/get-work-order.md) | read |  |
| [List Job Work Orders](actions/list-job-work-orders.md) | read |  |
| [List Work Orders](actions/list-work-orders.md) | read |  |
| [Update Work Order](actions/update-work-order.md) | update |  |

### Work Order Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Statuses](actions/list-statuses.md) | read |  |
| [List Work Order Statuses](actions/list-work-order-statuses.md) | read |  |
| [Update Work Order Status](actions/update-work-order-status.md) | update |  |

### Work Order Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Work Order Types](actions/list-work-order-types.md) | read |  |

