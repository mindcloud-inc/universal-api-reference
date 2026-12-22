# <img src="https://images.mindcloud.co/apps/icons/idd-hq2to-o8-logos_1775148170272.jpeg" alt="Fintoc logo" width="28" height="28"> Fintoc: Universal API

Fintoc API integration for payments, transfers, direct debit, and bank movement data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fintoc/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fintoc.com
- **Vendor API docs:** https://docs.fintoc.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fintoc/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Bank Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account from Fintoc. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from Fintoc. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Link Intent](actions/create-link-intent.md) | create | Creates a link intent in Fintoc. |
| [Create Payment Link](actions/create-payment-link.md) | create | Creates a payment link in Fintoc. |
| [Create Transfer](actions/create-transfer.md) | create | Creates a transfer in Fintoc. |
| [Get Link](actions/get-link.md) | read | Retrieves a link from Fintoc. |
| [Get Payment Intent](actions/get-payment-intent.md) | read | Retrieves a payment intent from Fintoc. |
| [Get Transfer](actions/get-transfer.md) | read | Retrieves a transfer from Fintoc. |
| [List Institutions](actions/list-institutions.md) | read | Retrieves institutions from Fintoc. |
| [List Links](actions/list-links.md) | read | Retrieves links from Fintoc. |
| [List Payment Intents](actions/list-payment-intents.md) | read | Retrieves payment intents from Fintoc. |
| [List Payment Links](actions/list-payment-links.md) | read | Retrieves payment links from Fintoc. |
| [List Transfers](actions/list-transfers.md) | read | Retrieves transfers from Fintoc. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Endpoint](actions/create-webhook-endpoint.md) | create | Creates a webhook endpoint in Fintoc. |
| [Get Webhook Endpoint](actions/get-webhook-endpoint.md) | read | Retrieves a webhook endpoint from Fintoc. |
| [List Webhook Endpoints](actions/list-webhook-endpoints.md) | read | Retrieves webhook endpoints from Fintoc. |
| [Update Webhook Endpoint](actions/update-webhook-endpoint.md) | update | Updates a webhook endpoint in Fintoc. |

