# <img src="https://images.mindcloud.co/apps/icons/images-10_1774543295136.png" alt="Scoro logo" width="28" height="28"> Scoro: Universal API

Manage contacts, projects, tasks, invoices, and professional services operations in Scoro.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scoro/latest
- **Category:** Productivity / Project Management
- **Actions:** 44
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.scoro.com
- **Vendor API docs:** https://api.scoro.com/api/v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scoro/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (44)

### Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [List Finance Accounts](actions/list-finance-accounts.md) | read | Retrieves finance accounts from Scoro. |
| [View Finance Account](actions/view-finance-account.md) | read | Retrieves finance account details from Scoro. |

### Calendar Events

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Calendar Event](actions/delete-calendar-event.md) | delete | Deletes an existing calendar event from Scoro. |
| [List Calendar Events](actions/list-calendar-events.md) | read | Retrieves calendar events from Scoro. |
| [Update Calendar Event](actions/update-calendar-event.md) | update | Updates an existing calendar event in Scoro. |
| [View Calendar Event](actions/view-calendar-event.md) | read | Retrieves calendar event details from Scoro. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Scoro. |
| [List Contact Filters](actions/list-contact-filters.md) | read | Retrieves contact filters from Scoro. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Scoro. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in Scoro. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Scoro. |
| [View Contact](actions/view-contact.md) | read | Retrieves contact details from Scoro. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes an existing file from Scoro. |
| [List Files](actions/list-files.md) | read | Retrieves files from Scoro. |
| [Update File](actions/update-file.md) | update | Updates an existing file in Scoro. |
| [View File](actions/view-file.md) | read | Retrieves file details from Scoro. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Scoro. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Scoro. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Scoro. |
| [View Project](actions/view-project.md) | read | Retrieves project details from Scoro. |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Purchase Order](actions/delete-purchase-order.md) | delete | Deletes an existing purchase order from Scoro. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves purchase orders from Scoro. |
| [Update Purchase Order](actions/update-purchase-order.md) | update | Updates an existing purchase order in Scoro. |
| [View Purchase Order](actions/view-purchase-order.md) | read | Retrieves purchase order details from Scoro. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [List Permission Sets](actions/list-permission-sets.md) | read | Retrieves permission sets from Scoro. |
| [View Permission Set](actions/view-permission-set.md) | read | Retrieves permission set details from Scoro. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Scoro. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Scoro. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Scoro. |
| [View Task](actions/view-task.md) | read | Retrieves task details from Scoro. |

### Tax Codes

| Action | Operation | Description |
| --- | --- | --- |
| [List VAT Codes](actions/list-vat-codes.md) | read | Retrieves VAT codes from Scoro. |
| [View VAT Code](actions/view-vat-code.md) | read | Retrieves VAT code details from Scoro. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Client Profile](actions/delete-client-profile.md) | delete | Deletes an existing client profile from Scoro. |
| [List Client Profiles](actions/list-client-profiles.md) | read | Retrieves client profiles from Scoro. |
| [List Event Resources](actions/list-event-resources.md) | read | Retrieves event resources from Scoro. |
| [List Finance Objects](actions/list-finance-objects.md) | read | Retrieves finance objects from Scoro. |
| [List Price List Variants](actions/list-price-list-variants.md) | read | Retrieves price list variants from Scoro. |
| [List Price Lists](actions/list-price-lists.md) | read | Retrieves price lists from Scoro. |
| [Update Client Profile](actions/update-client-profile.md) | update | Updates an existing client profile in Scoro. |
| [View Client Profile](actions/view-client-profile.md) | read | Retrieves client profile details from Scoro. |
| [View Event Resource](actions/view-event-resource.md) | read | Retrieves event resource details from Scoro. |
| [View Price List](actions/view-price-list.md) | read | Retrieves price list details from Scoro. |
| [View Price List Variant](actions/view-price-list-variant.md) | read | Retrieves price list variant details from Scoro. |

### Warehouses

| Action | Operation | Description |
| --- | --- | --- |
| [List Depots](actions/list-depots.md) | read | Retrieves depots from Scoro. |

