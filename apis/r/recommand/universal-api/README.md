# <img src="https://images.mindcloud.co/apps/icons/recommand-icon_1776085763374.png" alt="Recommand logo" width="28" height="28"> Recommand: Universal API

Recommand API integration for managing Peppol companies, documents, recipients, webhooks, playgrounds, suppliers, customers, and labels.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/recommand/latest
- **Category:** Commerce / Procurement
- **Actions:** 57
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://recommand.eu
- **Vendor API docs:** https://recommand.eu/en/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Authentication](actions/verify-authentication.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recommand/actions/verify-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (57)

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Authentication](actions/verify-authentication.md) | read | Validates the current Recommand API credentials. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in Recommand. |
| [Delete Company](actions/delete-company.md) | delete | Deletes an existing company from Recommand. |
| [Get Company](actions/get-company.md) | read | Retrieves a company record from Recommand. |
| [List Companies](actions/list-companies.md) | read | Retrieves company records from the Recommand API. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in Recommand. |
| [Verify Company](actions/verify-company.md) | read | Verifies a company profile in Recommand. |

### Company Document Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company Document Type](actions/create-company-document-type.md) | create | Creates a new company document type in Recommand. |
| [Delete Company Document Type](actions/delete-company-document-type.md) | delete | Deletes a company document type from Recommand. |
| [Get Company Document Type](actions/get-company-document-type.md) | read | Retrieves a company document type from Recommand. |
| [List Company Document Types](actions/list-company-document-types.md) | read | Retrieves company document types from Recommand. |
| [Update Company Document Type](actions/update-company-document-type.md) | update | Updates an existing company document type in Recommand. |

### Company Identifier

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company Identifier](actions/create-company-identifier.md) | create | Creates a new company identifier in Recommand. |
| [Delete Company Identifier](actions/delete-company-identifier.md) | delete | Deletes a company identifier from Recommand. |
| [Get Company Identifier](actions/get-company-identifier.md) | read | Retrieves a company identifier from Recommand. |
| [List Company Identifiers](actions/list-company-identifiers.md) | read | Retrieves company identifier records from Recommand. |
| [Update Company Identifier](actions/update-company-identifier.md) | update | Updates an existing company identifier in Recommand. |

### Company Notification Email Addresse

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company Notification Email Address](actions/create-company-notification-email-address.md) | create | Creates a company notification email address in Recommand. |
| [Delete Company Notification Email Address](actions/delete-company-notification-email-address.md) | delete | Deletes a company notification email address from Recommand. |
| [Get Company Notification Email Address](actions/get-company-notification-email-address.md) | read | Retrieves a company notification email address from Recommand. |
| [List Company Notification Email Addresses](actions/list-company-notification-email-addresses.md) | read | Retrieves company notification email addresses from Recommand. |
| [Update Company Notification Email Address](actions/update-company-notification-email-address.md) | update | Updates a company notification email address in Recommand. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from Recommand. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer record from Recommand. |
| [List Customers](actions/list-customers.md) | read | Retrieves customer records from the Recommand API. |
| [Upsert Customer](actions/upsert-customer.md) | create | Finds a customer in Recommand, or creates one if no match is found. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Label to Document](actions/assign-label-to-document.md) | update | Assigns a label to a Recommand document. |
| [Delete Document](actions/delete-document.md) | delete | Deletes an existing document from Recommand. |
| [Download Document Package](actions/download-document-package.md) | read | Downloads a document package from Recommand. |
| [Get Document](actions/get-document.md) | read | Retrieves a document record from Recommand. |
| [Inbox](actions/inbox.md) | read | Retrieves documents from the Recommand inbox. |
| [List Documents](actions/list-documents.md) | read | Retrieves document records from the Recommand API. |
| [Mark Document as Read](actions/mark-document-as-read.md) | update | Updates a Recommand document as read. |
| [Render Document Preview](actions/render-document-preview.md) | read | Retrieves a rendered preview for a Recommand document. |
| [Unassign Label from Document](actions/unassign-label-from-document.md) | delete | Removes a label from a Recommand document. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [Create Label](actions/create-label.md) | create | Creates a new label in Recommand. |
| [Delete Label](actions/delete-label.md) | delete | Deletes an existing label from Recommand. |
| [Get Label](actions/get-label.md) | read | Retrieves a label record from Recommand. |
| [List Labels](actions/list-labels.md) | read | Retrieves label records from the Recommand API. |
| [Update Label](actions/update-label.md) | update | Updates an existing label in Recommand. |

### Playground

| Action | Operation | Description |
| --- | --- | --- |
| [Create Playground](actions/create-playground.md) | create | Creates a new playground in Recommand. |
| [Get Playground](actions/get-playground.md) | read | Retrieves the current playground from Recommand. |

### Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Search Directory](actions/search-directory.md) | read | Finds recipients in the Recommand directory. |
| [Verify Document Support](actions/verify-document-support.md) | read | Verifies document support for a Recommand recipient. |
| [Verify Recipient](actions/verify-recipient.md) | read | Verifies a recipient in the Recommand directory. |

### Sending

| Action | Operation | Description |
| --- | --- | --- |
| [Send Document](actions/send-document.md) | create | Sends a document through the Recommand network. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Label to Supplier](actions/assign-label-to-supplier.md) | update | Assigns a label to a Recommand supplier. |
| [Delete Supplier](actions/delete-supplier.md) | delete | Deletes an existing supplier from Recommand. |
| [Get Supplier](actions/get-supplier.md) | read | Retrieves a supplier record from Recommand. |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves supplier records from the Recommand API. |
| [Unassign Label from Supplier](actions/unassign-label-from-supplier.md) | delete | Removes a label from a Recommand supplier. |
| [Upsert Supplier](actions/upsert-supplier.md) | create | Finds a supplier in Recommand, or creates one if no match is found. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Recommand. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Recommand. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook record from Recommand. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhook records from the Recommand API. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Recommand. |

