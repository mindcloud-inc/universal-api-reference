# Ramp: Native API Reference

A consolidated summary of Ramp's API configuration and 17 documented operations, with links to official documentation.

- **Official docs:** https://docs.ramp.com/developer-api/v1/overview/introduction
- **API base URL:** `https://{environment}/developer/v1/`

## Authentication

### Custom

Token Based

### Credentials

- **Client ID:** `clientID` · required
- **Client Secret:** `clientSecret` · required
- **Environment:** `environment` · optional · Keep api.ramp.com for your live Ramp account. Enter demo-api.ramp.com only if your Client ID and Client Secret come from an app created in the Ramp sandbox (demo.ramp.com).

Send these headers with each API request:

```http
Authorization: Bearer <custom.accessToken>
```

[Official authentication documentation](https://docs.ramp.com/developer-api/v1/api/authorization)

## API conventions

Request bodies use JSON.

Shared headers:

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json; charset=utf-8` |

The next-page cursor is read from `page.next`.

## Pagination

Use `page_size` in the query string to set the page size (default 100; accepted range 2–100). Use `start` in the query string as the pagination cursor. Follow the complete next-page URL returned by the API.

## Endpoints (17 documented)

| Operation | Method & path | Vendor docs |
| --- | --- | --- |
| [Add Purchase Order Line Items](actions/add-purchase-order-line-items.md) | `POST purchase-orders/:purchaseOrderId/line-items` | [docs](https://docs.ramp.com/developer-api/v1/api/purchase-orders#post-developer-v1-purchase-orders-purchase-order-id-line-items) |
| [Archive Purchase Order](actions/archive-purchase-order.md) | `POST purchase-orders/:purchaseOrderId/archive` | [docs](https://docs.ramp.com/developer-api/v1/api/purchase-orders#post-developer-v1-purchase-orders-purchase-order-id-archive) |
| [Create Purchase Order](actions/create-purchase-order.md) | `POST purchase-orders` | [docs](https://docs.ramp.com/developer-api/v1/api/purchase-orders#post-developer-v1-purchase-orders) |
| [Delete Purchase Order Line Item](actions/delete-purchase-order-line-item.md) | `DELETE purchase-orders/:purchaseOrderId/line-items/:lineItemId` | [docs](https://docs.ramp.com/developer-api/v1/api/purchase-orders#delete-developer-v1-purchase-orders-purchase-order-id-line-items-line-item-id) |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | `DELETE webhooks/:webhookId` | [docs](https://docs.ramp.com/developer-api/v1/webhooks) |
| [Fetch Purchase Order](actions/fetch-purchase-order.md) | `GET purchase-orders/:purchaseOrderId` | [docs](https://docs.ramp.com/developer-api/v1/api/purchase-orders#get-developer-v1-purchase-orders-purchase-order-id) |
| [Get Transaction](actions/get-transaction.md) | `GET transactions/:transactionId` | [docs](https://docs.ramp.com/developer-api/v1/api/transactions#get-developer-v1-transactions-transaction-id) |
| [List Bills](actions/list-bills.md) | `GET bills` | [docs](https://docs.ramp.com/developer-api/v1/api/bills#get-developer-v1-bills) |
| [List Purchase Orders](actions/list-purchase-orders.md) | `GET purchase-orders` | [docs](https://docs.ramp.com/developer-api/v1/api/purchase-orders#get-developer-v1-purchase-orders) |
| [List Receipts](actions/list-receipts.md) | `GET receipts` | [docs](https://docs.ramp.com/developer-api/v1/api/receipts) |
| [List Transactions](actions/list-transactions.md) | `GET transactions` | [docs](https://docs.ramp.com/developer-api/v1/api/transactions) |
| [List Vendors](actions/list-vendors.md) | `GET vendors` | [docs](https://docs.ramp.com/developer-api/v1/api/vendors) |
| [Subscribe To Events](actions/subscribe-to-events.md) | `POST webhooks` |  |
| [Update Purchase Order](actions/update-purchase-order.md) | `PATCH purchase-orders/:purchaseOrderId` | [docs](https://docs.ramp.com/developer-api/v1/api/purchase-orders#patch-developer-v1-purchase-orders-purchase-order-id) |
| [Update Purchase Order Line Item](actions/update-purchase-order-line-item.md) | `PATCH purchase-orders/:purchaseOrderId/line-items/:lineItemId` | [docs](https://docs.ramp.com/developer-api/v1/api/purchase-orders#patch-developer-v1-purchase-orders-purchase-order-id-line-items-line-item-id) |
| [Upload a new memo for a transaction](actions/upload-transaction-memo.md) | `POST memos/:transactionId` | [docs](https://docs.ramp.com/developer-api/v1/api/transactions#get-developer-v1-transactions-transaction-id) |
| [Verify Webhook Endpoint](actions/verify-webhook-endpoint.md) | `POST webhooks/:webhookId/verify` | [docs](https://docs.ramp.com/developer-api/v1/webhooks) |
