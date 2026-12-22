# <img src="https://images.mindcloud.co/apps/icons/revenuecat-icon_1776711610698.png" alt="RevenueCat logo" width="28" height="28"> RevenueCat: Universal API

RevenueCat is a subscription and in-app purchase platform for managing projects, apps, products, offerings, entitlements, customers, metrics, integrations, and purchase lifecycle operations through the RevenueCat REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/revenueCat/latest
- **Actions:** 95
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.revenuecat.com
- **Vendor API docs:** https://www.revenuecat.com/docs/api-v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/revenueCat/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (95)

### App

| Action | Operation | Description |
| --- | --- | --- |
| [Create App](actions/create-app.md) | create | Creates a new app in RevenueCat. |
| [Delete App](actions/delete-app.md) | delete | Deletes an existing app from RevenueCat. |
| [Get App](actions/get-app.md) | read | Retrieves an app from RevenueCat. |
| [List Apps](actions/list-apps.md) | read | Retrieves apps from RevenueCat. |
| [Update App](actions/update-app.md) | update | Updates an existing app in RevenueCat. |

### App Public Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Public API Keys](actions/get-app-public-api-keys.md) | read | Retrieves app public API keys from RevenueCat. |

### Audit Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Audit Logs](actions/list-audit-logs.md) | read | Retrieves audit logs from RevenueCat. |

### Chart

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chart Data](actions/get-chart-data.md) | read | Retrieves chart data from RevenueCat. |

### Chart Option

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chart Options](actions/get-chart-options.md) | read | Retrieves chart options from RevenueCat. |

### Collaborator

| Action | Operation | Description |
| --- | --- | --- |
| [List Collaborators](actions/list-collaborators.md) | read | Retrieves collaborators from RevenueCat. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in RevenueCat. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from RevenueCat. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from RevenueCat. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from RevenueCat. |

### Customer Alias

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Aliases](actions/get-customer-aliases.md) | read | Retrieves a customer's aliases from RevenueCat. |

### Customer Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Attributes](actions/get-customer-attributes.md) | read | Retrieves a customer's attributes from RevenueCat. |
| [Set Customer Attributes](actions/set-customer-attributes.md) | update | Updates a customer's attributes in RevenueCat. |

### Customer Entitlement

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Active Entitlements](actions/get-customer-active-entitlements.md) | read | Retrieves a customer's active entitlements from RevenueCat. |

### Customer Offering Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Customer Offering](actions/assign-customer-offering.md) | update | Assigns or clears a customer offering override in RevenueCat. |

### Customer Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [Transfer Customer](actions/transfer-customer.md) | update | Transfers a customer's subscriptions and purchases to another RevenueCat customer. |

### Customer Virtual Currency

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Virtual Currencies](actions/get-customer-virtual-currencies.md) | read | Retrieves a customer's virtual currency balances from RevenueCat. |

### Customer Virtual Currency Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Update Customer Virtual Currency Balance](actions/update-customer-virtual-currency-balance.md) | update | Updates a virtual currency balance in RevenueCat without a transaction. |

### Entitlement

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Entitlement](actions/archive-entitlement.md) | update | Archives an entitlement in RevenueCat. |
| [Create Entitlement](actions/create-entitlement.md) | create | Creates a new entitlement in RevenueCat. |
| [Delete Entitlement](actions/delete-entitlement.md) | delete | Deletes an existing entitlement from RevenueCat. |
| [Get Entitlement](actions/get-entitlement.md) | read | Retrieves an entitlement from RevenueCat. |
| [List Entitlements](actions/list-entitlements.md) | read | Retrieves entitlements from RevenueCat. |
| [Unarchive Entitlement](actions/unarchive-entitlement.md) | update | Unarchives an entitlement in RevenueCat. |
| [Update Entitlement](actions/update-entitlement.md) | update | Updates an existing entitlement in RevenueCat. |

### Entitlement Product Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Products To Entitlement](actions/attach-products-to-entitlement.md) | update | Attaches products to an entitlement in RevenueCat. |

### Entitlement Product Detachment

| Action | Operation | Description |
| --- | --- | --- |
| [Detach Products From Entitlement](actions/detach-products-from-entitlement.md) | update | Detaches products from an entitlement in RevenueCat. |

### Granted Entitlement

| Action | Operation | Description |
| --- | --- | --- |
| [Grant Customer Entitlement](actions/grant-customer-entitlement.md) | create | Grants an entitlement to a RevenueCat customer. |

### Granted Entitlement Revocation

| Action | Operation | Description |
| --- | --- | --- |
| [Revoke Granted Customer Entitlement](actions/revoke-granted-customer-entitlement.md) | delete | Revokes a granted customer entitlement in RevenueCat. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Invoices](actions/list-customer-invoices.md) | read | Retrieves a customer's invoices from RevenueCat. |

### Invoice File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Invoice File](actions/get-customer-invoice-file.md) | read | Retrieves a customer invoice file from RevenueCat. |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Overview Metrics](actions/get-overview-metrics.md) | read | Retrieves overview metrics from RevenueCat. |

### Offering

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Offering](actions/archive-offering.md) | update | Archives an offering in RevenueCat. |
| [Create Offering](actions/create-offering.md) | create | Creates a new offering in RevenueCat. |
| [Delete Offering](actions/delete-offering.md) | delete | Deletes an offering and packages from RevenueCat. |
| [Get Offering](actions/get-offering.md) | read | Retrieves an offering from RevenueCat. |
| [List Offerings](actions/list-offerings.md) | read | Retrieves offerings from RevenueCat. |
| [Unarchive Offering](actions/unarchive-offering.md) | update | Unarchives an offering in RevenueCat. |
| [Update Offering](actions/update-offering.md) | update | Updates an existing offering in RevenueCat. |

### Offering Package Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Package To Offering](actions/attach-package-to-offering.md) | update |  |

### Package

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Package](actions/delete-package.md) | delete | Deletes an existing package from RevenueCat. |
| [Get Package](actions/get-package.md) | read | Retrieves a package from RevenueCat. |
| [List Offering Packages](actions/list-offering-packages.md) | read | Retrieves packages attached to an offering in RevenueCat. |
| [Update Package](actions/update-package.md) | update | Updates an existing package in RevenueCat. |

### Package Product Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Products To Package](actions/attach-products-to-package.md) | update | Attaches products to a package in RevenueCat. |

### Package Product Detachment

| Action | Operation | Description |
| --- | --- | --- |
| [Detach Products From Package](actions/detach-products-from-package.md) | update | Detaches products from a package in RevenueCat. |

### Paywall

| Action | Operation | Description |
| --- | --- | --- |
| [Create Paywall](actions/create-paywall.md) | create | Creates a new paywall in RevenueCat. |
| [Delete Paywall](actions/delete-paywall.md) | delete | Deletes an existing paywall from RevenueCat. |
| [Get Paywall](actions/get-paywall.md) | read | Retrieves a paywall from RevenueCat. |
| [List Paywalls](actions/list-paywalls.md) | read | Retrieves paywalls from RevenueCat. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Product](actions/archive-product.md) | update | Archives a product in RevenueCat. |
| [Create Product](actions/create-product.md) | create | Creates a new product in RevenueCat. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from RevenueCat. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from RevenueCat. |
| [List Entitlement Products](actions/list-entitlement-products.md) | read | Retrieves products attached to an entitlement in RevenueCat. |
| [List Package Products](actions/list-package-products.md) | read | Retrieves products attached to a package in RevenueCat. |
| [List Products](actions/list-products.md) | read | Retrieves products from RevenueCat. |
| [Unarchive Product](actions/unarchive-product.md) | update | Unarchives a product in RevenueCat. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in RevenueCat. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in RevenueCat. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from RevenueCat. |

### Purchase

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase](actions/get-purchase.md) | read | Retrieves a purchase from RevenueCat. |
| [List Customer Purchases](actions/list-customer-purchases.md) | read | Retrieves a customer's purchases from RevenueCat. |
| [List Purchases](actions/list-purchases.md) | read |  |

### Purchase Entitlement

| Action | Operation | Description |
| --- | --- | --- |
| [List Purchase Entitlements](actions/list-purchase-entitlements.md) | read | Retrieves entitlements for a purchase in RevenueCat. |

### Purchase Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Refund Purchase](actions/refund-purchase.md) | update | Refunds a Web Billing purchase in RevenueCat. |

### Restored Purchase

| Action | Operation | Description |
| --- | --- | --- |
| [Restore Customer Purchase By Order ID](actions/restore-customer-purchase-by-order-id.md) | update | Restores a Google Play purchase by order ID in RevenueCat. |

### Store Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product In Store](actions/create-product-in-store.md) | create | Pushes a product to the App Store in RevenueCat. |

### Storekit Config

| Action | Operation | Description |
| --- | --- | --- |
| [Get App StoreKit Config](actions/get-app-store-kit-config.md) | read | Retrieves an app StoreKit configuration from RevenueCat. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves a subscription from RevenueCat. |
| [List Customer Subscriptions](actions/list-customer-subscriptions.md) | read | Retrieves a customer's subscriptions from RevenueCat. |
| [List Subscriptions](actions/list-subscriptions.md) | read |  |

### Subscription Cancellation

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | update | Cancels an active Web Billing subscription in RevenueCat. |

### Subscription Entitlement

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscription Entitlements](actions/list-subscription-entitlements.md) | read | Retrieves entitlements for a subscription in RevenueCat. |

### Subscription Management Url

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription Authenticated Management URL](actions/get-subscription-authenticated-management-url.md) | read | Retrieves an authenticated subscription management URL from RevenueCat. |

### Subscription Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Refund Subscription](actions/refund-subscription.md) | update | Refunds an active Web Billing subscription in RevenueCat. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscription Transactions](actions/list-subscription-transactions.md) | read | Retrieves transactions for a subscription in RevenueCat. |

### Transaction Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Refund Subscription Transaction](actions/refund-subscription-transaction.md) | update | Refunds a Play Store or Galaxy subscription transaction in RevenueCat. |

### Virtual Currency

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Virtual Currency](actions/archive-virtual-currency.md) | update | Archives a virtual currency in RevenueCat. |
| [Create Virtual Currency](actions/create-virtual-currency.md) | create | Creates a new virtual currency in RevenueCat. |
| [Delete Virtual Currency](actions/delete-virtual-currency.md) | delete | Deletes an existing virtual currency from RevenueCat. |
| [Get Virtual Currency](actions/get-virtual-currency.md) | read | Retrieves a virtual currency from RevenueCat. |
| [List Virtual Currencies](actions/list-virtual-currencies.md) | read | Retrieves virtual currencies from RevenueCat. |
| [Unarchive Virtual Currency](actions/unarchive-virtual-currency.md) | update | Unarchives a virtual currency in RevenueCat. |
| [Update Virtual Currency](actions/update-virtual-currency.md) | update | Updates an existing virtual currency in RevenueCat. |

### Virtual Currency Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Virtual Currency Transaction](actions/create-customer-virtual-currency-transaction.md) | create | Creates a virtual currency transaction in RevenueCat. |

### Webhook Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Integration](actions/create-webhook-integration.md) | create | Creates a new webhook integration in RevenueCat. |
| [Delete Webhook Integration](actions/delete-webhook-integration.md) | delete | Deletes an existing webhook integration from RevenueCat. |
| [Get Webhook Integration](actions/get-webhook-integration.md) | read | Retrieves a webhook integration from RevenueCat. |
| [List Webhook Integrations](actions/list-webhook-integrations.md) | read | Retrieves webhook integrations from RevenueCat. |
| [Update Webhook Integration](actions/update-webhook-integration.md) | update | Updates an existing webhook integration in RevenueCat. |

