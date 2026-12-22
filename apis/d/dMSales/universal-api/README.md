# <img src="https://images.mindcloud.co/apps/icons/favicon-app-dmsales-com-48x48_1777315707981.png" alt="DMSales logo" width="28" height="28"> DMSales: Universal API

DMSales is a sales prospecting and customer engagement platform. This integration exposes DMSales projects, contacts, segments, events, validation, TechScope, and account information through the DMSales REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dMSales/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dmsales.com/en/
- **Vendor API docs:** https://app.dmsales.com/api-doc/default

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dMSales/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read | Retrieves contact details from DMSales. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from DMSales. |

### Contact Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Events](actions/list-contact-events.md) | read | Retrieves contact events from DMSales. |

### Contact Involvement

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Involvement](actions/get-contact-involvement.md) | read | Retrieves contact involvement details from DMSales. |

### Contact Note

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Note](actions/add-contact-note.md) | create | Creates a contact note in DMSales. |
| [Delete Contact Note](actions/delete-contact-note.md) | delete | Deletes an existing contact note from DMSales. |
| [Edit Contact Note](actions/edit-contact-note.md) | update | Updates an existing contact note in DMSales. |

### Contact Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Statuses](actions/list-contact-statuses.md) | read | Retrieves contact statuses from DMSales. |

### Contact Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Contact Tags](actions/autocomplete-contact-tags.md) | read | Finds contact tags in DMSales by partial tag. |

### Custom Event

| Action | Operation | Description |
| --- | --- | --- |
| [Add Custom Event](actions/add-custom-event.md) | create | Creates a custom event in DMSales. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in DMSales. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from DMSales. |

### Refer Score Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Refer Score Report ID](actions/get-refer-score-report-id.md) | read | Retrieves a Refer Score report ID from DMSales. |

### Search

| Action | Operation | Description |
| --- | --- | --- |
| [List Searches](actions/list-searches.md) | read | Retrieves searches from DMSales. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create | Creates a new segment in DMSales. |
| [List Segments](actions/list-segments.md) | read | Retrieves segments from DMSales. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from DMSales. |

### Wallet Points

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wallet Points](actions/get-wallet-points.md) | read | Retrieves wallet points from DMSales. |

