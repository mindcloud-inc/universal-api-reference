# <img src="https://images.mindcloud.co/apps/icons/vsco-logo-png-seeklogo-432328_1773765428489.png" alt="VSCO Workspace logo" width="28" height="28"> VSCO Workspace: Universal API

Manage studio leads, jobs, galleries, orders, and payments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vSCOWorkspace/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.vsco.co/workspace
- **Vendor API docs:** https://workspace.vsco.co/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Studio](actions/get-my-studio.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vSCOWorkspace/actions/get-my-studio/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in VSCO Workspace. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from VSCO Workspace. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from VSCO Workspace. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in VSCO Workspace. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in VSCO Workspace. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from VSCO Workspace. |
| [List Events](actions/list-events.md) | read | Retrieves events from VSCO Workspace. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in VSCO Workspace. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Create File](actions/create-file.md) | create | Creates a new file in VSCO Workspace. |
| [Get File](actions/get-file.md) | read | Retrieves a file from VSCO Workspace. |
| [List Files](actions/list-files.md) | read | Retrieves files from VSCO Workspace. |

### Gallery

| Action | Operation | Description |
| --- | --- | --- |
| [Create Gallery](actions/create-gallery.md) | create | Creates a new gallery in VSCO Workspace. |
| [Get Gallery](actions/get-gallery.md) | read | Retrieves a gallery from VSCO Workspace. |
| [List Galleries](actions/list-galleries.md) | read | Retrieves galleries from VSCO Workspace. |
| [Update Gallery](actions/update-gallery.md) | update | Updates an existing gallery in VSCO Workspace. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create | Creates a new job in VSCO Workspace. |
| [Get Job](actions/get-job.md) | read | Retrieves a job from VSCO Workspace. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves jobs from VSCO Workspace. |
| [Update Job](actions/update-job.md) | update | Updates an existing job in VSCO Workspace. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order for Job](actions/create-order-for-job.md) | create | Creates a new order for a job in VSCO Workspace. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from VSCO Workspace. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from VSCO Workspace. |
| [List Orders for Job](actions/list-orders-for-job.md) | read | Retrieves orders for a job in VSCO Workspace. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in VSCO Workspace. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Payment to Order](actions/apply-payment-to-order.md) | create | Applies a payment to an order in VSCO Workspace. |
| [Create Payment](actions/create-payment.md) | create | Creates a new payment in VSCO Workspace. |
| [Get Payment](actions/get-payment.md) | read | Retrieves a payment from VSCO Workspace. |
| [List Payments](actions/list-payments.md) | read | Retrieves payments from VSCO Workspace. |
| [List Payments for Job](actions/list-payments-for-job.md) | read | Retrieves payments for a job in VSCO Workspace. |

### Studio

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Studio](actions/get-my-studio.md) | read | Retrieves your studio details from VSCO Workspace. |

