# <img src="https://images.mindcloud.co/apps/icons/stigg_1776872230622.png" alt="Stigg logo" width="28" height="28"> Stigg: Universal API

Stigg is a pricing, packaging, entitlements, subscriptions, and usage metering platform with a GraphQL API for managing customers, subscriptions, product catalog entities, entitlements, and billing workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/stigg/latest
- **Category:** Commerce
- **Actions:** 60
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.stigg.io
- **Vendor API docs:** https://docs.stigg.io/api-and-sdks/api-reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [API Key Scope](actions/api-key-scope.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stigg/actions/api-key-scope/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (60)

### Addon

| Action | Operation | Description |
| --- | --- | --- |
| [Create One Addon](actions/create-one-addon.md) | create |  |
| [Get Addon By Ref ID](actions/get-addon-by-ref-id.md) | read |  |

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [API Key Scope](actions/api-key-scope.md) | read |  |
| [List API Keys](actions/api-keys.md) | read |  |

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Integrations](actions/integrations.md) | read |  |

### Available Scope

| Action | Operation | Description |
| --- | --- | --- |
| [Available Scopes](actions/available-scopes.md) | read |  |

### Bulk Usage Report

| Action | Operation | Description |
| --- | --- | --- |
| [Report Usage Bulk](actions/report-usage-bulk.md) | create |  |

### Coupon

| Action | Operation | Description |
| --- | --- | --- |
| [Get Coupon](actions/get-coupon.md) | read |  |
| [List Coupons](actions/list-coupons.md) | read |  |

### Credit Grant

| Action | Operation | Description |
| --- | --- | --- |
| [Credit Grants](actions/credit-grants.md) | read |  |

### Credit Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Credit Usage](actions/credit-usage.md) | read |  |

### Credits Ledger

| Action | Operation | Description |
| --- | --- | --- |
| [Credits Ledger](actions/credits-ledger.md) | read |  |

### Custom Currency

| Action | Operation | Description |
| --- | --- | --- |
| [Custom Currencies](actions/custom-currencies.md) | read |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Update One Customer](actions/update-one-customer.md) | update |  |

### Customer Portal

| Action | Operation | Description |
| --- | --- | --- |
| [Customer Portal](actions/customer-portal.md) | read |  |

### Customer Provisioning

| Action | Operation | Description |
| --- | --- | --- |
| [Provision Customer](actions/provision-customer.md) | create |  |

### Customer Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Customer Resources](actions/customer-resources.md) | read |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer By Ref ID](actions/get-customer-by-ref-id.md) | read |  |
| [List Customers](actions/list-customers.md) | read |  |

### Entitlement

| Action | Operation | Description |
| --- | --- | --- |
| [Get Entitlement](actions/get-entitlement.md) | read |  |
| [Get Entitlements With Summary](actions/get-entitlements-with-summary.md) | read |  |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Environments](actions/environments.md) | read |  |
| [Get Current Environment](actions/get-current-environment.md) | read |  |

### Event Log

| Action | Operation | Description |
| --- | --- | --- |
| [Event Logs](actions/event-logs.md) | read |  |

### Event Report

| Action | Operation | Description |
| --- | --- | --- |
| [Report Event](actions/report-event.md) | create |  |

### Experiment

| Action | Operation | Description |
| --- | --- | --- |
| [Experiment](actions/experiment.md) | read |  |
| [Experiments](actions/experiments.md) | read |  |

### Feature

| Action | Operation | Description |
| --- | --- | --- |
| [List Features](actions/features.md) | read |  |

### Feature Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Feature Groups](actions/list-feature-groups.md) | read |  |

### Offer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Offer](actions/get-offer.md) | read |  |
| [Offers](actions/offers.md) | read |  |

### Package Entitlement

| Action | Operation | Description |
| --- | --- | --- |
| [Package Entitlements](actions/package-entitlements.md) | read |  |

### Package Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Package Group](actions/get-package-group.md) | read |  |
| [List Package Groups](actions/list-package-groups.md) | read |  |
| [Package Group](actions/package-group.md) | read |  |

### Payment Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Session](actions/create-payment-session.md) | create |  |

### Paywall

| Action | Operation | Description |
| --- | --- | --- |
| [Get Paywall](actions/paywall.md) | read |  |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Create One Plan](actions/create-one-plan.md) | create |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create One Product](actions/create-one-product.md) | create |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read |  |

### Sdk Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Get SDK Configuration](actions/sdk-configuration.md) | read |  |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create |  |
| [Update One Subscription](actions/update-one-subscription.md) | update |  |

### Subscription Cancellation

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | delete |  |

### Subscription Plans

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plan By Ref ID](actions/get-plan-by-ref-id.md) | read |  |
| [List Addons](actions/list-addons.md) | read |  |
| [List Plans](actions/list-plans.md) | read |  |

### Subscription Provisioning

| Action | Operation | Description |
| --- | --- | --- |
| [Provision Subscription](actions/provision-subscription.md) | create |  |

### Subscription Provisioning V2

| Action | Operation | Description |
| --- | --- | --- |
| [Provision Subscription V2](actions/provision-subscription-v2.md) | create |  |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Active Subscriptions](actions/get-active-subscriptions.md) | read |  |
| [Get Subscription](actions/get-subscription.md) | read |  |
| [List Customer Subscriptions](actions/list-customer-subscriptions.md) | read |  |
| [List Subscriptions](actions/list-subscriptions.md) | read |  |

### Usage Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Usage Events](actions/list-usage-events.md) | read |  |

### Usage History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage History](actions/get-usage-history.md) | read |  |

### Usage Report

| Action | Operation | Description |
| --- | --- | --- |
| [Report Usage](actions/report-usage.md) | create |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Current User](actions/current-user.md) | read |  |
| [Members](actions/members.md) | read |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Hook](actions/hook.md) | read |  |
| [Hooks](actions/hooks.md) | read |  |

