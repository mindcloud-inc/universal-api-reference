# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-20-as-14_1776707945537.png" alt="Pabbly Subscription Billing logo" width="28" height="28"> Pabbly Subscription Billing: Universal API

Manage Pabbly Subscription Billing customers, subscriptions, products, plans, coupons, invoices, payment methods, transactions, refunds, client portal sessions, and payment gateways through Pabbly's REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pabblySubscriptionBilling/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 88
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pabbly.com/subscriptions/
- **Vendor API docs:** https://apidocs.pabbly.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List All Customers](actions/list-all-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-all-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (88)

### Checkouts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Checkout Page By Product Id](actions/get-checkout-page-by-product-id.md) | read |  |
| [Get Hosted Page Data](actions/get-hosted-page-data.md) | read |  |

### Coupons

| Action | Operation | Description |
| --- | --- | --- |
| [Create Coupon](actions/create-coupon.md) | create |  |
| [Delete Coupon](actions/delete-coupon.md) | delete |  |
| [List All Coupons By Product](actions/list-all-coupons-by-product.md) | read |  |

### Credit Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Add Credit](actions/add-credit.md) | create |  |
| [Deduct Credit](actions/deduct-credit.md) | create |  |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Fields](actions/get-custom-fields.md) | read |  |
| [Update Custom Fields to Subscription](actions/update-custom-fields-to-subscription.md) | update |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |
| [Create Customer With Subscription](actions/create-customer-with-subscription.md) | create |  |
| [Delete Customer](actions/delete-customer.md) | delete |  |
| [Get Customer Purchase Information](actions/get-customer-purchase-information.md) | read |  |
| [Get Single Customer via Customer Email](actions/get-single-customer-via-customer-email.md) | read |  |
| [Get Single Customer via Customer ID](actions/get-single-customer-via-customer-id.md) | read |  |
| [List All Customers](actions/list-all-customers.md) | read |  |
| [Update Customer Detail](actions/update-customer-detail.md) | update |  |

### Dashboards

| Action | Operation | Description |
| --- | --- | --- |
| [Dashboard Stats](actions/dashboard-stats.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Metered Invoice](actions/create-metered-invoice.md) | create |  |
| [Delete Invoice](actions/delete-invoice.md) | delete |  |
| [Get Single Invoice](actions/get-single-invoice.md) | read |  |
| [List All Invoices](actions/list-all-invoices.md) | read |  |
| [List All Invoices By Customer Id](actions/list-all-invoices-by-customer-id.md) | read |  |
| [List All Transactions By Invoice Id](actions/list-all-transactions-by-invoice-id.md) | read |  |
| [Record Failed Payment Invoice](actions/record-failed-payment-invoice.md) | update |  |
| [Record Payment Invoice](actions/record-payment-invoice.md) | update |  |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Method](actions/create-payment-method.md) | create |  |
| [Get Add Card URL](actions/get-add-card-url.md) | read |  |
| [List All Payment Gateways](actions/list-all-payment-gateways.md) | read |  |
| [List All Payment Methods By Customer Id](actions/list-all-payment-methods-by-customer-id.md) | read |  |
| [Update Payment Method For Existing Customer](actions/update-payment-method-for-existing-customer.md) | update |  |

### Product Variants

| Action | Operation | Description |
| --- | --- | --- |
| [Create Addon](actions/create-addon.md) | create |  |
| [Create Addon Category](actions/create-addon-category.md) | create |  |
| [Delete Addon](actions/delete-addon.md) | delete |  |
| [Delete Addon Category](actions/delete-addon-category.md) | delete |  |
| [Get Single Addon](actions/get-single-addon.md) | read |  |
| [Get Single Addon Category](actions/get-single-addon-category.md) | read |  |
| [List All Addon Categories By Product ID](actions/list-all-addon-categories-by-product-id.md) | read |  |
| [List All Addons](actions/list-all-addons.md) | read |  |
| [Update Addon](actions/update-addon.md) | update |  |
| [Update Addon Category](actions/update-addon-category.md) | update |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Delete Product](actions/delete-product.md) | delete |  |
| [Get Single Product By Product ID](actions/get-single-product-by-product-id.md) | read |  |
| [List All Product](actions/list-all-product.md) | read |  |
| [Update Product](actions/update-product.md) | update |  |

### Refunds

| Action | Operation | Description |
| --- | --- | --- |
| [List All Refund By Customer Id](actions/list-all-refund-by-customer-id.md) | read |  |
| [Payment Refund](actions/payment-refund.md) | create |  |
| [Record Refund](actions/record-refund.md) | create |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Create Manual Report](actions/create-manual-report.md) | create |  |
| [Create Monthly Recurring Revenue Status](actions/create-monthly-recurring-revenue-status.md) | read |  |
| [Create Net-Revenue Status](actions/create-net-revenue-status.md) | read |  |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client Portal API Session](actions/create-client-portal-api-session.md) | create |  |

### Subscription Plans

| Action | Operation | Description |
| --- | --- | --- |
| [Create Plan](actions/create-plan.md) | create |  |
| [Delete Plan](actions/delete-plan.md) | delete |  |
| [Get Multiplan Details](actions/get-multiplan-details.md) | read |  |
| [Get single Plan by Plan ID](actions/get-single-plan-by-plan-id.md) | read |  |
| [List All Multiplans](actions/list-all-multiplans.md) | read |  |
| [List All Plans](actions/list-all-plans.md) | read |  |
| [List All Plans By Product ID](actions/list-all-plans-by-product-id.md) | read |  |
| [Update Plan](actions/update-plan.md) | update |  |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription For Existing Customer](actions/cancel-subscription-for-existing-customer.md) | update |  |
| [Change Subscription Billing Date](actions/change-subscription-billing-date.md) | update |  |
| [Create Subscription For Existing Customer](actions/create-subscription-for-existing-customer.md) | create |  |
| [Delete Subscription](actions/delete-subscription.md) | delete |  |
| [Get Scheduled Subscription](actions/get-scheduled-subscription.md) | read |  |
| [Get Single Subscription](actions/get-single-subscription.md) | read |  |
| [List All Subscriptions](actions/list-all-subscriptions.md) | read |  |
| [List All Subscriptions By Customer Id](actions/list-all-subscriptions-by-customer-id.md) | read |  |
| [Subscription Update Charges](actions/subscription-update-charges.md) | update |  |
| [Update Subscription](actions/update-subscription.md) | update |  |
| [Upgrade Downgrade Subscription](actions/upgrade-downgrade-subscription.md) | update |  |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Transaction](actions/delete-transaction.md) | delete |  |
| [List All Transactions By Customer Id](actions/list-all-transactions-by-customer-id.md) | read |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Affiliate Clicks](actions/affiliate-clicks.md) | read |  |
| [Affiliate Links](actions/affiliate-links.md) | read |  |
| [Create Commission](actions/create-commission.md) | create |  |
| [Create Commission Rule](actions/create-commission-rule.md) | create |  |
| [Create License](actions/create-license.md) | create |  |
| [Delete Clicks](actions/delete-clicks.md) | delete |  |
| [Delete License](actions/delete-license.md) | delete |  |
| [Delete License Code](actions/delete-license-code.md) | delete |  |
| [Get License Codes](actions/get-license-codes.md) | read |  |
| [Get Single License](actions/get-single-license.md) | read |  |
| [List All Licenses](actions/list-all-licenses.md) | read |  |
| [List Commissions](actions/list-commissions.md) | read |  |
| [Update Commission](actions/update-commission.md) | update |  |
| [Update License](actions/update-license.md) | update |  |

