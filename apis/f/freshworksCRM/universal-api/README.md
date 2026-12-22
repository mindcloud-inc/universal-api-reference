# <img src="https://images.mindcloud.co/apps/icons/freshworks-crm_1771969888167.png" alt="Freshworks CRM logo" width="28" height="28"> Freshworks CRM: Universal API

Manage contacts, accounts, deals, tasks, and CRM searches

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/freshworksCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 107
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.freshworks.com/crm/suite/
- **Vendor API docs:** https://developers.freshworks.com/crm/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contact Fields](actions/list-contact-fields.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/list-contact-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (107)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Delete Accounts](actions/bulk-delete-accounts.md) | delete | Deletes multiple sales accounts from Freshworks CRM. |
| [Bulk Upsert Accounts](actions/bulk-upsert-accounts.md) | update | Finds or creates multiple sales accounts in Freshworks CRM. |
| [Clone Account](actions/clone-account.md) | create | Creates a sales account by cloning one in Freshworks CRM. |
| [Create Sales Account](actions/create-sales-account.md) | create | Creates a new sales account in Freshworks CRM. |
| [Delete Sales Account](actions/delete-sales-account.md) | delete | Deletes an existing sales account from Freshworks CRM. |
| [Forget Account](actions/forget-account.md) | delete | Permanently deletes a sales account from Freshworks CRM. |
| [Get Sales Account](actions/get-sales-account.md) | read | Retrieves a sales account from Freshworks CRM. |
| [List Sales Account Fields](actions/list-sales-account-fields.md) | read | Retrieves sales account fields from Freshworks CRM. |
| [List Sales Accounts](actions/list-sales-accounts.md) | read | Retrieves sales accounts from a view in Freshworks CRM. |
| [Update Account Team](actions/update-account-team.md) | update | Updates team members for a sales account in Freshworks CRM. |
| [Update Sales Account](actions/update-sales-account.md) | update | Updates an existing sales account in Freshworks CRM. |
| [Upsert Account](actions/upsert-account.md) | update | Finds a sales account in Freshworks CRM, or creates one when none match. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contacts To List](actions/add-contacts-to-list.md) | update | Adds contacts to a list in Freshworks CRM. |
| [Bulk Assign Contact Owner](actions/bulk-assign-contact-owner.md) | update | Updates contact owners in Freshworks CRM in bulk. |
| [Bulk Delete Contacts](actions/bulk-delete-contacts.md) | delete | Deletes multiple contacts from Freshworks CRM. |
| [Bulk Delete Custom Module Records](actions/bulk-delete-custom-module-records.md) | delete | Deletes multiple custom module records from Freshworks CRM. |
| [Bulk Upsert Contacts](actions/bulk-upsert-contacts.md) | update | Finds or creates multiple contacts in Freshworks CRM. |
| [Clone Contact](actions/clone-contact.md) | create | Creates a contact by cloning one in Freshworks CRM. |
| [Clone Custom Module Record](actions/clone-custom-module-record.md) | create | Creates a custom module record by cloning one in Freshworks CRM. |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Freshworks CRM. |
| [Create Custom Module](actions/create-custom-module.md) | create | Creates a custom module in Freshworks CRM. |
| [Create Custom Module Field](actions/create-custom-module-field.md) | create | Creates a custom module field in Freshworks CRM. |
| [Create Custom Module Record](actions/create-custom-module-record.md) | create | Creates a custom module record in Freshworks CRM. |
| [Create List](actions/create-list.md) | create | Creates a new list in Freshworks CRM. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Freshworks CRM. |
| [Delete Custom Module](actions/delete-custom-module.md) | delete | Deletes a custom module from Freshworks CRM. |
| [Delete Custom Module Record](actions/delete-custom-module-record.md) | delete | Deletes a custom module record from Freshworks CRM. |
| [Forget Contact](actions/forget-contact.md) | delete | Permanently deletes a contact from Freshworks CRM. |
| [Forget Custom Module Record](actions/forget-custom-module-record.md) | delete | Permanently deletes a custom module record from Freshworks CRM. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Freshworks CRM. |
| [Get Custom Module](actions/get-custom-module.md) | read | Retrieves a custom module from Freshworks CRM. |
| [Get Custom Module Record](actions/get-custom-module-record.md) | read | Retrieves a custom module record from Freshworks CRM. |
| [List Contact Activities](actions/list-contact-activities.md) | read | Retrieves activities for a contact in Freshworks CRM. |
| [List Contact Fields](actions/list-contact-fields.md) | read | Retrieves contact fields from Freshworks CRM. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from a view in Freshworks CRM. |
| [List Contacts In List](actions/list-contacts-in-list.md) | read | Retrieves contacts from a list in Freshworks CRM. |
| [List Custom Module Fields](actions/list-custom-module-fields.md) | read | Retrieves custom module fields from Freshworks CRM. |
| [List Lists](actions/list-lists.md) | read | Retrieves all lists from Freshworks CRM. |
| [Lookup Search](actions/lookup-search.md) | read | Finds matching lookup records in Freshworks CRM. |
| [Move Contacts Between Lists](actions/move-contacts-between-lists.md) | update | Moves contacts between lists in Freshworks CRM. |
| [Remove Contacts From List](actions/remove-contacts-from-list.md) | update | Removes contacts from a list in Freshworks CRM. |
| [Search Records](actions/search-records.md) | read | Finds matching records in Freshworks CRM. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Freshworks CRM. |
| [Update Contact Team](actions/update-contact-team.md) | update | Updates team members for a contact in Freshworks CRM. |
| [Update Custom Module](actions/update-custom-module.md) | update | Updates a custom module in Freshworks CRM. |
| [Update Custom Module Record](actions/update-custom-module-record.md) | update | Updates a custom module record in Freshworks CRM. |
| [Update List](actions/update-list.md) | update | Updates an existing list in Freshworks CRM. |
| [Upsert Contact](actions/upsert-contact.md) | update | Finds a contact in Freshworks CRM, or creates one if no match is found. |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Assign Document Owner](actions/bulk-assign-document-owner.md) | update | Updates document owners in Freshworks CRM in bulk. |
| [Bulk Delete Deals](actions/bulk-delete-deals.md) | delete | Deletes multiple deals from Freshworks CRM. |
| [Bulk Delete Documents](actions/bulk-delete-documents.md) | delete | Deletes multiple documents from Freshworks CRM. |
| [Bulk Restore Documents](actions/bulk-restore-documents.md) | update | Restores multiple documents in Freshworks CRM. |
| [Bulk Update Documents](actions/bulk-update-documents.md) | update | Updates multiple documents in Freshworks CRM. |
| [Bulk Upsert Deals](actions/bulk-upsert-deals.md) | update | Finds or creates multiple deals in Freshworks CRM. |
| [Clone Deal](actions/clone-deal.md) | create | Creates a deal by cloning one in Freshworks CRM. |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in Freshworks CRM. |
| [Create Document](actions/create-document.md) | create | Creates a new document in Freshworks CRM. |
| [Delete Deal](actions/delete-deal.md) | delete | Deletes an existing deal from Freshworks CRM. |
| [Delete Document](actions/delete-document.md) | delete | Deletes an existing document from Freshworks CRM. |
| [Forget Deal](actions/forget-deal.md) | delete | Permanently deletes a deal from Freshworks CRM. |
| [Forget Document](actions/forget-document.md) | delete | Permanently deletes a document from Freshworks CRM. |
| [Get Deal](actions/get-deal.md) | read | Retrieves a deal from Freshworks CRM. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Freshworks CRM. |
| [List Deal Fields](actions/list-deal-fields.md) | read | Retrieves deal fields from Freshworks CRM. |
| [List Deals](actions/list-deals.md) | read | Retrieves deals from a view in Freshworks CRM. |
| [Manage Deal Products](actions/manage-deal-products.md) | update | Updates products on a deal in Freshworks CRM. |
| [Manage Document Products](actions/manage-document-products.md) | update | Updates products on a document in Freshworks CRM. |
| [Restore Document](actions/restore-document.md) | update | Restores a document in Freshworks CRM. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in Freshworks CRM. |
| [Update Deal Team](actions/update-deal-team.md) | update | Updates team members for a deal in Freshworks CRM. |
| [Update Document](actions/update-document.md) | update | Updates an existing document in Freshworks CRM. |
| [Upsert Deal](actions/upsert-deal.md) | update | Finds a deal in Freshworks CRM, or creates one if no match is found. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Create File](actions/create-file.md) | create | Uploads a file to Freshworks CRM. |
| [Create Link](actions/create-link.md) | create | Creates a document link in Freshworks CRM. |
| [List Files And Links](actions/list-files-and-links.md) | read | Retrieves files and links for a contact in Freshworks CRM. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a new note in Freshworks CRM. |
| [Delete Note](actions/delete-note.md) | delete | Deletes an existing note from Freshworks CRM. |
| [Update Note](actions/update-note.md) | update | Updates an existing note in Freshworks CRM. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Assign Product Owner](actions/bulk-assign-product-owner.md) | update | Updates product owners in Freshworks CRM in bulk. |
| [Bulk Delete Products](actions/bulk-delete-products.md) | delete | Deletes multiple products from Freshworks CRM. |
| [Bulk Restore Products](actions/bulk-restore-products.md) | update | Restores multiple products in Freshworks CRM. |
| [Bulk Update Products](actions/bulk-update-products.md) | update | Updates multiple products in Freshworks CRM. |
| [Create Product](actions/create-product.md) | create | Creates a new product in Freshworks CRM. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from Freshworks CRM. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Freshworks CRM. |
| [Get Related Products](actions/get-related-products.md) | read | Retrieves related products from Freshworks CRM. |
| [Manage Product Prices](actions/manage-product-prices.md) | update | Updates product prices in Freshworks CRM. |
| [Restore Product](actions/restore-product.md) | update | Restores a product in Freshworks CRM. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Freshworks CRM. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Appointment](actions/create-appointment.md) | create | Creates a new appointment in Freshworks CRM. |
| [Create Manual Call Log](actions/create-manual-call-log.md) | create | Creates a manual call log in Freshworks CRM. |
| [Create Sales Activity](actions/create-sales-activity.md) | create | Creates a new sales activity in Freshworks CRM. |
| [Create Task](actions/create-task.md) | create | Creates a new task in Freshworks CRM. |
| [Delete Appointment](actions/delete-appointment.md) | delete | Deletes an existing appointment from Freshworks CRM. |
| [Delete Sales Activity](actions/delete-sales-activity.md) | delete | Deletes an existing sales activity from Freshworks CRM. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Freshworks CRM. |
| [Get Appointment](actions/get-appointment.md) | read | Retrieves a appointment from Freshworks CRM. |
| [Get Job Status](actions/get-job-status.md) | read | Retrieves job status from Freshworks CRM. |
| [Get Sales Activity](actions/get-sales-activity.md) | read | Retrieves a sales activity from Freshworks CRM. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Freshworks CRM. |
| [List Appointments](actions/list-appointments.md) | read | Retrieves all appointments from Freshworks CRM. |
| [List Sales Activities](actions/list-sales-activities.md) | read | Retrieves sales activities from Freshworks CRM. |
| [List Sales Activity Fields](actions/list-sales-activity-fields.md) | read | Retrieves sales activity fields from Freshworks CRM. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves all tasks from Freshworks CRM. |
| [Update Appointment](actions/update-appointment.md) | update | Updates an existing appointment in Freshworks CRM. |
| [Update Sales Activity](actions/update-sales-activity.md) | update | Updates an existing sales activity in Freshworks CRM. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Freshworks CRM. |

