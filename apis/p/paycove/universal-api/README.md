# <img src="https://images.mindcloud.co/apps/icons/paycove_1774886481848.png" alt="Paycove logo" width="28" height="28"> Paycove: Universal API

Automate invoicing, payments, and financial reporting

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/paycove/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.paycove.io/
- **Vendor API docs:** https://docs.paycove.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paycove/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get Application Status](actions/get-application-status.md) | read | Retrieves a gateway application status from Paycove. |
| [Start Or Continue Gateway Application](actions/start-or-continue-gateway-application.md) | create | Starts or continues a gateway application in Paycove. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from Paycove. |
| [Get Contact Details](actions/get-contact-details.md) | read | Retrieves a contact from Paycove. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Paycove. |
| [Update Contact](actions/update-contact.md) | update | Updates a contact in Paycove. |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a deal in Paycove. |
| [Delete Deal](actions/delete-deal.md) | delete | Deletes a deal from Paycove. |
| [Get Deal Details](actions/get-deal-details.md) | read | Retrieves a deal from Paycove. |
| [List Deals](actions/list-deals.md) | read | Retrieves deals from Paycove. |
| [Reassign To New CRM Deal](actions/reassign-to-new-crm-deal.md) | update | Updates a Paycove deal with a new CRM deal ID. |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [List Deal Scheduled Payments](actions/list-deal-scheduled-payments.md) | read | Retrieves scheduled payments for a Paycove deal. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Organization](actions/delete-organization.md) | delete | Deletes an organization from Paycove. |
| [Get Organization Details](actions/get-organization-details.md) | read | Retrieves an organization from Paycove. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Paycove. |
| [Update Organization](actions/update-organization.md) | update | Updates an organization in Paycove. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates an account in Paycove. |
| [Create Checkout Session](actions/create-checkout-session.md) | create | Creates a checkout session in Paycove. |
| [Create Deal Scheduled Payments](actions/create-deal-scheduled-payments.md) | create | Creates scheduled payments for a Paycove deal. |
| [Create Fee](actions/create-fee.md) | create | Creates a fee for a Paycove deal. |
| [Invite Users](actions/invite-users.md) | create | Invites users to a Paycove account. |
| [Legal Accept](actions/legal-accept.md) | create | Creates a legal acceptance token in Paycove. |
| [Update Deal Scheduled Payments](actions/update-deal-scheduled-payments.md) | update | Updates scheduled payments for a Paycove deal. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [List Scheduled Payments](actions/list-scheduled-payments.md) | read | Retrieves scheduled payments from Paycove. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a product in Paycove. |
| [Delete Product](actions/delete-product.md) | delete | Deletes a product from Paycove. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Paycove. |
| [List Products](actions/list-products.md) | read | Retrieves products from Paycove. |
| [Update Product](actions/update-product.md) | update | Updates a product in Paycove. |

### Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Issue Refund](actions/issue-refund.md) | create | Issues a refund in Paycove. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Paycove. |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create | Creates a webhook subscription in Paycove. |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | delete | Deletes a webhook subscription from Paycove. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhook subscriptions from Paycove. |

