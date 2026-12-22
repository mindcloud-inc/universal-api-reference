# <img src="https://images.mindcloud.co/apps/icons/fingertip_1775760014678.png" alt="Fingertip logo" width="28" height="28"> Fingertip: Universal API

Manage bookings, invoices, forms, and products

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fingertip/latest
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fingertip.com
- **Vendor API docs:** https://docs.fingertip.com/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Health Check](actions/get-health-check.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fingertip/actions/get-health-check/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (39)

### Block

| Action | Operation | Description |
| --- | --- | --- |
| [Create Block](actions/create-block.md) | create |  |
| [List Blocks](actions/list-blocks.md) | read |  |

### Blog Post

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blog Post](actions/get-blog-post.md) | read |  |
| [List Blog Posts](actions/list-blog-posts.md) | read |  |

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [List Bookings](actions/list-bookings.md) | read |  |

### Event Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Type](actions/get-event-type.md) | read |  |
| [List Event Types](actions/list-event-types.md) | read |  |

### Form Response

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Responses](actions/list-form-responses.md) | read |  |

### Form Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Template](actions/get-form-template.md) | read |  |
| [List Form Templates](actions/list-form-templates.md) | read |  |

### Health Check

| Action | Operation | Description |
| --- | --- | --- |
| [Get Health Check](actions/get-health-check.md) | read |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Orders](actions/list-orders.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Page](actions/delete-page.md) | delete |  |
| [Delete Site](actions/delete-site.md) | delete |  |
| [List Sites](actions/list-sites.md) | read |  |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create |  |
| [Get Page](actions/get-page.md) | read |  |
| [List Pages](actions/list-pages.md) | read |  |
| [Update Page](actions/update-page.md) | update |  |

### Page Theme

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page Theme](actions/get-page-theme.md) | read |  |
| [Update Page Theme](actions/update-page-theme.md) | update |  |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site](actions/create-site.md) | create |  |
| [Get Site](actions/get-site.md) | read |  |
| [Update Site](actions/update-site.md) | update |  |

### Site Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Analytics](actions/get-site-analytics.md) | read |  |

### Site Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site Contact](actions/create-site-contact.md) | create |  |
| [List Site Contacts](actions/list-site-contacts.md) | read |  |

### Site Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site Membership](actions/create-site-membership.md) | create |  |
| [List Site Memberships](actions/list-site-memberships.md) | read |  |
| [Update Site Membership](actions/update-site-membership.md) | update |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |
| [Update Webhook](actions/update-webhook.md) | update |  |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read |  |
| [List Workspaces](actions/list-workspaces.md) | read |  |
| [Update Workspace](actions/update-workspace.md) | update |  |

