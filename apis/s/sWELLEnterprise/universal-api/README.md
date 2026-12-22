# <img src="https://images.mindcloud.co/apps/icons/s-wellenterprise_1776270137455.png" alt="SWELLEnterprise logo" width="28" height="28"> SWELLEnterprise: Universal API

Manage CRM, billing, projects, forms, and client portals

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sWELLEnterprise/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://swellsystem.com
- **Vendor API docs:** https://dashboard.swellsystem.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Portal Configuration](actions/get-portal-configuration.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sWELLEnterprise/actions/get-portal-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in SWELLEnterprise. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create Contacts](actions/bulk-create-contacts.md) | create | Creates multiple contacts in SWELLEnterprise. |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in SWELLEnterprise. |

### Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | create | Creates a new estimate in SWELLEnterprise. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in SWELLEnterprise. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in SWELLEnterprise. |

### Portal Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Portal Configuration](actions/get-portal-configuration.md) | read | Retrieves portal configuration from SWELLEnterprise. |

### Portal Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Company To Portal](actions/invite-company-to-portal.md) | create | Sends a portal invitation to a company in SWELLEnterprise. |
| [Invite Contact To Portal](actions/invite-contact-to-portal.md) | create | Sends a portal invitation to a contact in SWELLEnterprise. |

### Portal Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Portal Token](actions/get-portal-token.md) | read | Retrieves a portal token from SWELLEnterprise. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in SWELLEnterprise. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in SWELLEnterprise. |

### Project Approval

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Project Approval](actions/approve-project-approval.md) | update | Approves a project approval in SWELLEnterprise. |
| [Create Project Approval](actions/create-project-approval.md) | create | Creates a project approval in SWELLEnterprise. |
| [Reject Project Approval](actions/reject-project-approval.md) | update | Rejects a project approval in SWELLEnterprise. |
| [Request Changes On Project Approval](actions/request-changes-on-project-approval.md) | update | Requests changes on a project approval in SWELLEnterprise. |

### Revision Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Revision Request](actions/create-revision-request.md) | create | Creates a revision request in SWELLEnterprise. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in SWELLEnterprise. |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create | Creates a webhook subscription in SWELLEnterprise. |
| [Regenerate Webhook Secret](actions/regenerate-webhook-secret.md) | update | Regenerates a webhook secret in SWELLEnterprise. |
| [Update Webhook Subscription](actions/update-webhook-subscription.md) | update | Updates a webhook subscription in SWELLEnterprise. |

