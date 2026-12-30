# <img src="https://images.mindcloud.co/apps/icons/vv_1772640224458.png" alt="Viewpoint Vista logo" width="28" height="28"> Viewpoint Vista: Universal API

Viewpoint Vista through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/viewpointVista/latest
- **Category:** Commerce / ERP
- **Actions:** 91
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://direct-api.xchange.trimble.com/reference/setup

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List AR Objects](actions/list-ar-objects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/list-ar-objects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "object": "batch_entries"
  }
}'
```

## Actions (91)

### Accounts Payable

| Action | Operation | Description |
| --- | --- | --- |
| [List AP Objects](actions/list-ap-objects.md) | read | Represents data found in Viewpoint® Vista™ AP programs |
| [Search AP Objects](actions/search-ap-objects.md) | read | Search objects found in the Viewpoint® Vista™ Accounts Payable (AP) programs. |

### Accounts Receivable

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Action](actions/create-customer-action.md) | create |  |
| [List AR Objects](actions/list-ar-objects.md) | read | Represents data found in Viewpoint® Vista™ AR programs |
| [Remove AR Batch Entry](actions/remove-ar-batch-entry.md) | create |  |
| [Search AR Objects](actions/search-ar-objects.md) | read | Search objects found in the Viewpoint® Vista™ Accounts Receivable (AR) programs. |
| [Update Customer Action](actions/update-customer-action.md) | update |  |
| [Update Vendor](actions/update-vendor.md) | update |  |

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Action Instance](actions/get-action-instance.md) | read | Vista processes write operations asynchronously. This endpoint allows the integration to confirm whether a batch or time entry was… |

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Post PO Purchase Order Batch](actions/post-po-purchase-order-batch.md) | create | Validate and post an PO Purchase Order Batch |
| [Upsert AP Invoice Batch](actions/upsert-ap-invoice-batch.md) | create |  |
| [Upsert Purchase Order Batch](actions/upsert-purchase-order-batch.md) | create | Upsert Purchase Order Batch |

### Contract Item

| Action | Operation | Description |
| --- | --- | --- |
| [Update Contract Item](actions/update-contract-item.md) | update |  |

### Contracts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contract](actions/create-contract.md) | create | Create a contract |
| [Update Contract](actions/update-contract.md) | update | Update a contract |

### Document Management

| Action | Operation | Description |
| --- | --- | --- |
| [List DM Objects](actions/list-dm-objects.md) | read | Represents data found in Viewpoint® Vista™ DM programs. |
| [Search DM Objects](actions/search-dm-objects.md) | read | Search objects found in the Viewpoint® Vista™ Document Management ( DM ) programs. |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Update Employee](actions/update-employee.md) | update |  |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee by PRCo and Employee](actions/get-employee-by-pr-co-and-employee.md) | read |  |

### Equipment Management

| Action | Operation | Description |
| --- | --- | --- |
| [List EM Objects](actions/list-em-objects.md) | read | Represents data found in Viewpoint® Vista™ EM programs. |
| [Search EM Objects](actions/search-em-objects.md) | read | Search data found in Viewpoint® Vista™ Equipment Management ( EM ) programs. |

### General Ledger

| Action | Operation | Description |
| --- | --- | --- |
| [List GL Objects](actions/list-gl-objects.md) | read | Represents data found in Viewpoint® Vista™ GL programs. |
| [Search GL Objects](actions/search-gl-objects.md) | read | Search objects found in the Viewpoint® Vista™ General Ledger (GL) programs. |

### Headquarters

| Action | Operation | Description |
| --- | --- | --- |
| [List HQ Objects](actions/list-hq-objects.md) | read | Represents data found in Viewpoint® Vista™ HQ programs. |
| [Search HQ Objects](actions/search-hq-objects.md) | read | Search objects found in Viewpoint® Vista™ Headquarters (HQ) programs. |

### Human Resources

| Action | Operation | Description |
| --- | --- | --- |
| [List HR Objects](actions/list-hr-objects.md) | read | Represents data found in Viewpoint® Vista™ HR programs. |
| [Search HR Objects](actions/search-hr-objects.md) | read | Search objects found in Viewpoint® Vista™ Human Resources (HR) programs. |

### Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [List IN Objects](actions/list-in-objects.md) | read | Represents data found in Viewpoint® Vista™ IN programs. |
| [Search IN Objects](actions/search-in-objects.md) | read | Search objects found in Viewpoint® Vista™ Inventory (IN) programs. |

### Invoice Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Add AP Invoice Batch](actions/add-ap-invoice-batch.md) | create |  |
| [Cancel AP Invoice Batch](actions/cancel-ap-invoice-batch.md) | delete |  |
| [Post AP Invoice Batch](actions/post-ap-invoice-batch.md) | create |  |

### Invoice Batch Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Add AP Invoice Batch Entry](actions/add-ap-invoice-batch-entry.md) | create |  |
| [Add Existing AP Invoice to Batch](actions/add-existing-ap-invoice-to-batch.md) | create |  |
| [List AP Invoice Batch Entries](actions/list-ap-invoice-batch-entries.md) | read |  |

### Job Cost

| Action | Operation | Description |
| --- | --- | --- |
| [List JC Objects](actions/list-jc-objects.md) | read | Represents data found in Viewpoint® Vista™ JC programs. |
| [Search JC Objects](actions/search-jc-objects.md) | read | Search objects found in Viewpoint® Vista™ Job Cost (JC) programs. |

### Job Phase

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job Phases](actions/create-job-phases.md) | create |  |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Create JC Job](actions/create-jc-job.md) | create | Adds a Job based on a contract |
| [Update JC Job](actions/update-jc-job.md) | update | Update a Job based on a contract |

### Material Sales

| Action | Operation | Description |
| --- | --- | --- |
| [List MS Objects](actions/list-ms-objects.md) | read | Represents data found in Viewpoint® Vista™ Material Sales V2 Direct API |
| [Search MS Objects](actions/search-ms-objects.md) | read | Search objects found in Viewpoint® Vista™ Material Sales V2 Direct API |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Add AR Adjustment](actions/add-ar-adjustment.md) | create |  |
| [Add Change Order Batch](actions/add-change-order-batch.md) | create |  |
| [Add Change Order Batch Entry](actions/add-change-order-batch-entry.md) | create |  |
| [Add Receipt Batch](actions/add-receipt-batch.md) | create |  |
| [Add Receipt Batch Entry](actions/add-receipt-batch-entry.md) | create |  |
| [Cancel Change Order Batch](actions/cancel-change-order-batch.md) | delete |  |
| [Post Change Order Batch](actions/post-change-order-batch.md) | create |  |
| [Search Batches](actions/search-batches.md) | read |  |
| [Upsert Cost Adjustment Batch](actions/upsert-cost-adjustment-batch.md) | create |  |
| [Upsert Receipt Batch](actions/upsert-receipt-batch.md) | create |  |

### Payroll

| Action | Operation | Description |
| --- | --- | --- |
| [Add AR Contract Invoice V1](actions/add-ar-contract-invoice-v1.md) | create | Adds a Contract based invoice. |
| [Add Credit Memo](actions/add-credit-memo.md) | create |  |
| [Add Many for the Cost Adjustment Batch Entries](actions/add-many-for-the-cost-adjustment-batch-entries.md) | create |  |
| [Add Many Time Batch Entries](actions/add-many-payroll-timecard-entries.md) | create | Add an array of time batch entries |
| [Add Non-Contract Invoice](actions/add-non-contract-invoice.md) | create | Adds a Non-Contract based invoice. |
| [Get Timecard Batch by Ryvit ID](actions/get-timecard-batch-by-ryvit-id.md) | read |  |
| [List PR Objects](actions/list-pr-objects.md) | read | Represents data found in Viewpoint® Vista™ PR programs. |
| [Post Cost Adjustment Batch](actions/post-cost-adjustment-batch.md) | create |  |
| [Post Invoice Batch](actions/post-invoice-batch.md) | create | Validate and post an AR Batch |
| [Post Payment Batch](actions/post-payment-batch.md) | create | Validate and post an AR Batch |
| [Search PR Objects](actions/search-pr-objects.md) | read | Search objects found in Viewpoint® Vista™ Payroll (PR) programs. |
| [Upsert AR Invoice Batch](actions/upsert-ar-invoice-batch.md) | create | Upsert Invoice Batch |
| [Upsert Invoice Batch](actions/upsert-invoice-batch.md) | create | Upsert Invoice Batch |
| [Upsert Timecard Batch](actions/upsert-timecard-batch.md) | create | Upsert TimeCard Batch |

### Pre-construction

| Action | Operation | Description |
| --- | --- | --- |
| [List Potential Projects](actions/list-potential-projects.md) | read | Represents Potential Project data in Viewpoint® Vista™. |
| [Search Potential Projects](actions/search-potential-projects.md) | read | Search Potential Project objects in Viewpoint® Vista™. |

### Project Management

| Action | Operation | Description |
| --- | --- | --- |
| [List PM Objects](actions/list-pm-objects.md) | read | Represents data found in Viewpoint® Vista™ PM programs. |
| [Search PM Objects](actions/search-pm-objects.md) | read | Search objects found in Viewpoint® Vista™ Project Management (PM) programs. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Add PO Purchase Order](actions/add-po-purchase-order.md) | create | Adds a Purchase Order |
| [List PO Objects](actions/list-po-objects.md) | read | Represents data found in Viewpoint® Vista™ PO programs. |
| [Search PO Objects](actions/search-po-objects.md) | read | Search objects found in Viewpoint® Vista™ Search (PO) programs. |

### Resource Allocations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource by HRCo and HRRef](actions/get-resource-by-hr-co-and-hr-ref.md) | read |  |

### Service Management

| Action | Operation | Description |
| --- | --- | --- |
| [Add SM Customer](actions/add-sm-customer.md) | create | Adds a new SM Customer Record. |
| [Add SM Work Order](actions/add-sm-work-order.md) | create | Adds a Service Management work order header and automatically creates default Scope 1 in SMWorkOrderScope. |
| [Change SM Customer](actions/change-sm-customer.md) | create | Changes an existing SM Customer |
| [Change SM Work Order](actions/change-sm-work-order.md) | create | Changes an existing Work Order record. |
| [Get Customer by RyvitId](actions/get-customer-by-ryvit-id.md) | read | Represents Info, Contacts and Notes tabs data found in Viewpoint® Vista™ SM Customer program. |
| [Get Customer by SMCo, CustGroup, Customer](actions/get-customer-by-sm-co-cust-group-customer.md) | read | Represents Info, Contacts and Notes tabs data found in Viewpoint® Vista™ SM Customer program. |
| [Get Customer by SMCustomerID](actions/get-customer-by-sm-customer-id.md) | read | Represents Info, Contacts and Notes tabs data found in Viewpoint® Vista™ SM Customer program. |
| [Get Service Site by SMServiceSiteID](actions/get-service-site-by-sm-service-site-id.md) | read | Represents Info, Serviceable Items, Contacts and Notes tabs data found in Viewpoint® Vista™ SM Service Site program. |
| [List SM Objects](actions/list-sm-objects.md) | read | Represents data found in Viewpoint® Vista™ SM programs. |
| [Search SM Objects](actions/search-sm-objects.md) | read | Search data found in Viewpoint® Vista™ Service Management ( SM ) programs. |

### Subcontract Ledger

| Action | Operation | Description |
| --- | --- | --- |
| [List SL Objects](actions/list-sl-objects.md) | read | Represents data found in Viewpoint® Vista™ SL programs. |
| [Search SL Objects](actions/search-sl-objects.md) | read | Search objects found in Viewpoint® Vista™ Subcontract Ledger (SL) programs. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Search Batch Entries](actions/search-batch-entries.md) | read |  |
| [Search Transactions](actions/search-transactions.md) | read |  |
| [Search Transactions Lines](actions/search-transactions-lines.md) | read |  |

### User Defined Tables

| Action | Operation | Description |
| --- | --- | --- |
| [List UD Objects](actions/list-ud-objects.md) | read | Represents data found in Viewpoint® Vista™ UD programs. |
| [Search UD Objects](actions/search-ud-objects.md) | read | Search objects found in Viewpoint® Vista™ User Defined Tables (UD) programs. |

