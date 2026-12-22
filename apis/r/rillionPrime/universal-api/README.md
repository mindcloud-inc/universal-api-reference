# <img src="https://images.mindcloud.co/apps/icons/images-2_1783094673766.png" alt="Rillion Prime Pay logo" width="28" height="28"> Rillion Prime Pay: Universal API

Connect to the Rillion Prime Pay API to manage payment approvals, schedules, suppliers, statuses, exports, and related payment operations from MindCloud.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rillionPrime/latest
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.rillion.com/
- **Vendor API docs:** https://rillion-prime-integration.readme.io/docs/using-the-api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Payments](actions/list-payments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/list-payments/run" \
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

### Audit

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Audit Logs](actions/list-payment-audit-logs.md) | read |  |

### Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Configuration Company](actions/create-payment-configuration-company.md) | create |  |
| [Create Payment Tenant Company Configuration](actions/create-payment-tenant-company-configuration.md) | create |  |
| [Create Payment Tenant Configuration](actions/create-payment-tenant-configuration.md) | create |  |
| [Create Payment Tenant Provider Configuration](actions/create-payment-tenant-provider-configuration.md) | create |  |
| [List Payment Configuration Providers](actions/list-payment-configuration-providers.md) | read |  |
| [List Payment Tenant Company Configurations](actions/list-payment-tenant-company-configurations.md) | read |  |
| [List Payment Tenant Configurations](actions/list-payment-tenant-configurations.md) | read |  |
| [List Payment Tenant Provider Configurations](actions/list-payment-tenant-provider-configurations.md) | read |  |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Payments](actions/approve-payments.md) | update |  |
| [Cancel Payments](actions/cancel-payments.md) | update |  |
| [Create Payment Approval](actions/create-payment-approval.md) | create |  |
| [Create Payment Export Job](actions/create-payment-export-job.md) | create |  |
| [Create Payment Schedule](actions/create-payment-schedule.md) | create |  |
| [Download Payment Image](actions/download-payment-image.md) | read |  |
| [List Payment Approvals](actions/list-payment-approvals.md) | read |  |
| [List Payment Images](actions/list-payment-images.md) | read |  |
| [List Payment Permissions](actions/list-payment-permissions.md) | read |  |
| [List Payment Schedules](actions/list-payment-schedules.md) | read |  |
| [List Payment Statuses](actions/list-payment-statuses.md) | read |  |
| [List Payments](actions/list-payments.md) | read |  |
| [Process Payments](actions/process-payments.md) | update |  |
| [Resend Payments](actions/resend-payments.md) | update |  |

### Suppliers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Supplier Grouping](actions/create-payment-supplier-grouping.md) | create |  |
| [List Payment Supplier Statuses](actions/list-payment-supplier-statuses.md) | read |  |
| [List Payment Suppliers](actions/list-payment-suppliers.md) | read |  |
| [List Pending Supplier Payments](actions/list-pending-supplier-payments.md) | read |  |
| [Search Payment Suppliers](actions/search-payment-suppliers.md) | read |  |
| [Update Payment Supplier](actions/update-payment-supplier.md) | update |  |
| [Update Payment Suppliers](actions/update-payment-suppliers.md) | update |  |

