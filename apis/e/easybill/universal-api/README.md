# <img src="https://images.mindcloud.co/apps/icons/easybill_1775166245574.png" alt="easybill logo" width="28" height="28"> easybill: Universal API

Manage easybill customers, contacts, documents, payments, products, projects, tasks, templates, inventory, and webhooks through the official easybill REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/easybill/latest
- **Category:** Commerce / Accounting
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.easybill.de/
- **Vendor API docs:** https://www.easybill.de/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easybill/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (33)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attachment](actions/get-attachment.md) | read | Retrieves an attachment from easybill by ID. |
| [List Attachments](actions/list-attachments.md) | read | Retrieves attachments from easybill. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from easybill by ID. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from easybill. |

### Discounts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Position Discount](actions/get-position-discount.md) | read | Retrieves a position discount from easybill by ID. |
| [Get Position Group Discount](actions/get-position-group-discount.md) | read | Retrieves a position group discount from easybill by ID. |
| [List Position Discounts](actions/list-position-discounts.md) | read | Retrieves position discounts from easybill. |
| [List Position Group Discounts](actions/list-position-group-discounts.md) | read | Retrieves position group discounts from easybill. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document](actions/get-document.md) | read | Retrieves a document from easybill by ID. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from easybill. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Position](actions/get-position.md) | read | Retrieves a position from easybill by ID. |
| [List Positions](actions/list-positions.md) | read | Retrieves positions from easybill. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from easybill by ID. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from easybill. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task](actions/get-task.md) | read | Retrieves a task from easybill by ID. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from easybill. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Text Template](actions/get-text-template.md) | read | Retrieves a text template from easybill by ID. |
| [List PDF Templates](actions/list-pdf-templates.md) | read | Retrieves PDF templates from easybill. |
| [List Text Templates](actions/list-text-templates.md) | read | Retrieves text templates from easybill. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Position Group](actions/get-position-group.md) | read | Retrieves a position group from easybill by ID. |
| [Get Post Box](actions/get-post-box.md) | read | Retrieves a post box from easybill by ID. |
| [Get Serial Number](actions/get-serial-number.md) | read | Retrieves a serial number from easybill by ID. |
| [Get Stock](actions/get-stock.md) | read | Retrieves a stock entry from easybill by ID. |
| [Get Time Tracking](actions/get-time-tracking.md) | read | Retrieves a time tracking from easybill by ID. |
| [List Position Groups](actions/list-position-groups.md) | read | Retrieves position groups from easybill. |
| [List Post Boxes](actions/list-post-boxes.md) | read | Retrieves post boxes from easybill. |
| [List Serial Numbers](actions/list-serial-numbers.md) | read | Retrieves serial numbers from easybill. |
| [List Stocks](actions/list-stocks.md) | read | Retrieves stock entries from easybill. |
| [List Time Trackings](actions/list-time-trackings.md) | read | Retrieves time trackings from easybill. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Login](actions/get-login.md) | read | Retrieves a login from easybill by ID. |
| [List Logins](actions/list-logins.md) | read | Retrieves logins from easybill. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Get WebHook](actions/get-web-hook.md) | read | Retrieves a webhook from easybill by ID. |
| [List WebHooks](actions/list-web-hooks.md) | read | Retrieves webhooks from easybill. |

