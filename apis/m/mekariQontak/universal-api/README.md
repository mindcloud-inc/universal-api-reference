# <img src="https://images.mindcloud.co/apps/icons/mekari-qontak_1776957706942.png" alt="Mekari Qontak logo" width="28" height="28"> Mekari Qontak: Universal API

Qontak CRM wrapper for Mekari's HMAC-signed CRM API surface.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mekariQontak/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 86
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.qontak.com/
- **Vendor API docs:** https://documenter.getpostman.com/view/22728681/2sAXxV6A5V

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Contact Fields](actions/get-contact-template.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mekariQontak/actions/get-contact-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (86)

### Approvals

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Approval Rules](actions/apply-approval-rules.md) | update | Applies approval rules in Mekari Qontak. |
| [List Approval Rules](actions/get-approval-rules.md) | read | Retrieves approval rules from Mekari Qontak. |
| [Toggle Approval Workflow](actions/toggle-approval-workflow.md) | update | Toggles a parallel approval workflow in Mekari Qontak. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in Mekari Qontak. |
| [Create Company Without Validation](actions/create-company-novalidate.md) | create | Creates a company in Mekari Qontak without validation. |
| [Delete Company](actions/delete-company.md) | delete | Deletes an existing company from Mekari Qontak. |
| [List Companies](actions/get-all-companies.md) | read | Retrieves companies from Mekari Qontak. |
| [Get Company](actions/get-company-by-id.md) | read | Retrieves a company from Mekari Qontak. |
| [Get Company Fields](actions/get-company-template.md) | read | Retrieves company fields from Mekari Qontak. |
| [Get Company Timeline](actions/get-company-timeline.md) | read | Retrieves a company timeline from Mekari Qontak. |
| [Update Company Without Validation](actions/update-company-novalidate.md) | update | Updates a company in Mekari Qontak without validation. |
| [Update Company Owner](actions/update-company-owner.md) | update | Updates a company owner in Mekari Qontak. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Mekari Qontak. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Mekari Qontak. |
| [List Contacts](actions/get-all-contacts.md) | read | Retrieves contacts from Mekari Qontak. |
| [List Contacts by Date](actions/get-all-contacts-date-search.md) | read | Finds contacts in Mekari Qontak using date filters. |
| [Get Contact Chat History](actions/get-contact-chat-history.md) | read | Retrieves contact chat history from Mekari Qontak. |
| [Get Contact Fields](actions/get-contact-template.md) | read | Retrieves contact fields from Mekari Qontak. |
| [Get Contact Timeline](actions/get-contact-timeline.md) | read | Retrieves a contact timeline from Mekari Qontak. |
| [Get Contact](actions/get-single-contact.md) | read | Retrieves a contact from Mekari Qontak. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Mekari Qontak. |
| [Update Contact Owner](actions/update-contact-owner.md) | update | Updates a contact owner in Mekari Qontak. |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Auto Assign Deal](actions/auto-assign-deal.md) | update | Automatically assigns deals in Mekari Qontak. |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in Mekari Qontak. |
| [Update Deal Permissions](actions/deal-permission.md) | update | Updates deal permissions in Mekari Qontak. |
| [Delete Deal](actions/delete-deal.md) | delete | Deletes an existing deal from Mekari Qontak. |
| [List Deal Full Fields](actions/get-all-deal-full-fields.md) | read | Retrieves all full deal fields from Mekari Qontak. |
| [List Deals](actions/get-all-deals.md) | read | Retrieves deals from Mekari Qontak. |
| [Get Deal by Channel Integration Room ID](actions/get-deal-by-channel-integration-room-id.md) | read | Retrieves a deal by channel integration room ID in Mekari Qontak. |
| [Get Deal Change Log](actions/get-deal-change-log.md) | read | Retrieves a deal change log from Mekari Qontak. |
| [Get Deal Chat History](actions/get-deal-chat-history.md) | read | Retrieves deal chat history from Mekari Qontak. |
| [Get Deal Full Fields](actions/get-deal-full-field.md) | read | Retrieves full deal fields from Mekari Qontak. |
| [Get Deal Creator](actions/get-deal-real-creator.md) | read | Retrieves a deal creator from Mekari Qontak. |
| [Get Deal SLA](actions/get-deal-sla.md) | read | Retrieves deal SLA details from Mekari Qontak. |
| [Get Deal Stage History](actions/get-deal-stage-history.md) | read | Retrieves deal stage history from Mekari Qontak. |
| [Get Deal Fields](actions/get-deal-template.md) | read | Retrieves deal fields from Mekari Qontak. |
| [Get Deal Timeline](actions/get-deal-timeline.md) | read | Retrieves a deal timeline from Mekari Qontak. |
| [Get Deal](actions/get-single-deal.md) | read | Retrieves a deal from Mekari Qontak. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in Mekari Qontak. |
| [Update Deal Attributes](actions/update-deal-attribute.md) | update | Updates deal attributes in Mekari Qontak. |
| [Update Deal Owner](actions/update-deal-owner.md) | update | Updates a deal owner in Mekari Qontak. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Geolocation](actions/create-geolocation.md) | create | Creates a new geolocation in Mekari Qontak. |
| [List Geolocations](actions/get-all-geolocations.md) | read | Retrieves geolocations from Mekari Qontak. |
| [Get Geolocation](actions/get-geolocation-by-id.md) | read | Retrieves a geolocation from Mekari Qontak. |
| [Update Geolocation](actions/update-geolocation.md) | update | Updates an existing geolocation in Mekari Qontak. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a new note in Mekari Qontak. |
| [Delete Note](actions/delete-note.md) | delete | Deletes an existing note from Mekari Qontak. |
| [List Notes](actions/get-all-notes.md) | read | Retrieves notes from Mekari Qontak. |
| [Get Note](actions/get-note-by-id.md) | read | Retrieves a note from Mekari Qontak. |
| [Update Note](actions/update-note.md) | update | Updates an existing note in Mekari Qontak. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Send Notification](actions/create-notification.md) | create | Sends a notification in Mekari Qontak. |
| [List Notifications](actions/get-all-notifications.md) | read | Retrieves notifications from Mekari Qontak. |
| [Get Notification](actions/get-notification-by-id.md) | read | Retrieves a notification from Mekari Qontak. |
| [Get Notification Fields](actions/get-notification-template.md) | read | Retrieves notification fields from Mekari Qontak. |
| [Mark All Notifications as Read](actions/mark-all-notifications-as-read.md) | update | Marks all notifications as read in Mekari Qontak. |
| [Mark Notification as Read](actions/mark-notification-as-read.md) | update | Marks a notification as read in Mekari Qontak. |

### Pipelines

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipelines](actions/get-all-pipelines.md) | read | Retrieves pipelines from Mekari Qontak. |
| [Get Pipeline](actions/get-single-pipeline.md) | read | Retrieves a pipeline from Mekari Qontak. |
| [List Pipeline Stages](actions/get-stages-from-pipeline.md) | read | Retrieves pipeline stages from Mekari Qontak. |

### Product Association

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product Association](actions/create-product-association.md) | create | Creates a product association in Mekari Qontak. |
| [Delete Product Association](actions/delete-product-association.md) | delete | Deletes a product association from Mekari Qontak. |
| [List Product Associations](actions/get-all-product-associations.md) | read | Retrieves product associations from Mekari Qontak. |
| [Get Product Association](actions/get-product-association-by-id.md) | read | Retrieves a product association from Mekari Qontak. |
| [Update Product Association](actions/update-product-association.md) | update | Updates a product association in Mekari Qontak. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Mekari Qontak. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from Mekari Qontak. |
| [List Products](actions/get-all-products.md) | read | Retrieves products from Mekari Qontak. |
| [Get Product](actions/get-product-by-id.md) | read | Retrieves a product from Mekari Qontak. |
| [Get Product Fields](actions/get-product-template.md) | read | Retrieves product fields from Mekari Qontak. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Mekari Qontak. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Category](actions/add-task-category.md) | create | Creates a task category in Mekari Qontak. |
| [Create Task](actions/create-task.md) | create | Creates a new task in Mekari Qontak. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Mekari Qontak. |
| [Delete Task Category](actions/delete-task-category.md) | delete | Deletes a task category from Mekari Qontak. |
| [List Tasks](actions/get-all-tasks.md) | read | Retrieves tasks from Mekari Qontak. |
| [Get Task](actions/get-task-by-id.md) | read | Retrieves a task from Mekari Qontak. |
| [List Task Categories](actions/get-task-category.md) | read | Retrieves task categories from Mekari Qontak. |
| [Get Task Fields](actions/get-task-template.md) | read | Retrieves task fields from Mekari Qontak. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Mekari Qontak. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket](actions/create-ticket.md) | create | Creates a new ticket in Mekari Qontak. |
| [Delete Ticket](actions/delete-ticket.md) | delete | Deletes an existing ticket from Mekari Qontak. |
| [List Tickets](actions/get-all-tickets.md) | read | Retrieves tickets from Mekari Qontak. |
| [Get Ticket](actions/get-single-ticket.md) | read | Retrieves a ticket from Mekari Qontak. |
| [List Ticket Pipelines](actions/get-ticket-pipelines.md) | read | Retrieves ticket pipelines from Mekari Qontak. |
| [Get Ticket Fields](actions/get-ticket-template.md) | read | Retrieves ticket fields from Mekari Qontak. |
| [Update Ticket](actions/update-ticket.md) | update | Updates an existing ticket in Mekari Qontak. |

