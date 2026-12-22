# <img src="https://images.mindcloud.co/apps/icons/id-vvk-i193-logos_1773859853284.jpeg" alt="Eduzz logo" width="28" height="28"> Eduzz: Universal API

Manage Eduzz accounts, products, sales, customers, and subscriptions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eduzz/latest
- **Category:** Commerce
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.eduzz.com
- **Vendor API docs:** https://developers.eduzz.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Profile](actions/get-account-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eduzz/actions/get-account-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Profile](actions/get-account-profile.md) | read | Retrieves the logged-in user profile from Eduzz. |

### Affiliate

| Action | Operation | Description |
| --- | --- | --- |
| [List Affiliates](actions/list-affiliates.md) | read | Retrieves affiliates from Eduzz using the provided filters. |

### Chargeback

| Action | Operation | Description |
| --- | --- | --- |
| [List Chargebacks](actions/list-chargebacks.md) | read | Retrieves chargebacks from Eduzz using the provided filters. |

### Checkout Cart

| Action | Operation | Description |
| --- | --- | --- |
| [Create Checkout Cart](actions/create-checkout-cart.md) | create | Creates a checkout cart in Eduzz. |

### Course

| Action | Operation | Description |
| --- | --- | --- |
| [List Courses](actions/list-courses.md) | read | Retrieves courses from Eduzz using the provided filters. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Eduzz using the provided filters. |

### Financial Statement

| Action | Operation | Description |
| --- | --- | --- |
| [Get Financial Statement](actions/get-financial-statement.md) | read | Retrieves a financial statement from Eduzz using provided filters. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves the producer's products from Eduzz. |

### Sale

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales](actions/list-sales.md) | read | Retrieves sales from Eduzz using the provided filters. |

### Sales Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sales Summary](actions/get-sales-summary.md) | read | Retrieves a sales summary from Eduzz using provided filters. |

### Student

| Action | Operation | Description |
| --- | --- | --- |
| [List Students](actions/list-students.md) | read | Retrieves students from Eduzz using the provided filters. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Details by Email](actions/get-customer-details-by-email.md) | read | Retrieves customer details from Eduzz by email address. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscription details from Eduzz for a date range. |

### Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [List Transfers](actions/list-transfers.md) | read | Retrieves transfer details from Eduzz using the provided filters. |

### Webhook Origin

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Origins](actions/list-webhook-origins.md) | read | Retrieves available webhook origins from Eduzz. |

### Webhook Sample Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Event Sample](actions/get-webhook-event-sample.md) | read | Retrieves a sample payload for an Eduzz webhook event. |

### Webhook Secret

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Secret](actions/get-webhook-secret.md) | read | Retrieves the webhook signing secret from Eduzz. |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create | Creates a webhook subscription in Eduzz. |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | delete | Deletes an existing webhook subscription from Eduzz. |
| [List Webhook Subscriptions](actions/list-webhook-subscriptions.md) | read | Retrieves all webhook subscriptions from Eduzz. |
| [Set Webhook Subscription Status](actions/set-webhook-subscription-status.md) | update | Updates the status of a webhook subscription in Eduzz. |
| [Update Webhook Subscription](actions/update-webhook-subscription.md) | update | Updates an existing webhook subscription in Eduzz. |

### Webhook Test

| Action | Operation | Description |
| --- | --- | --- |
| [Request Webhook Test](actions/request-webhook-test.md) | create | Requests a test delivery for an Eduzz webhook subscription. |

