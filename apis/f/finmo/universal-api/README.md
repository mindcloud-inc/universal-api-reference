# <img src="https://images.mindcloud.co/apps/icons/images-2_1773623957293.jpeg" alt="Finmo logo" width="28" height="28"> Finmo: Universal API

Manage wallets, customers, payins, payouts, and refunds

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/finmo/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.finmo.net
- **Vendor API docs:** https://docs.finmo.net/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Wallets](actions/list-wallets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finmo/actions/list-wallets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Finmo. |
| [Disable Customer](actions/disable-customer.md) | update | Disables an existing customer in Finmo. |
| [Enable Customer](actions/enable-customer.md) | update | Enables an existing customer in Finmo. |
| [Get Customer](actions/get-customer.md) | read | Finds a customer in Finmo by ID. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from the Finmo platform. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Finmo. |

### Payin

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payin](actions/create-payin.md) | create | Creates a new payin in Finmo. |
| [List Payins](actions/list-payins.md) | read | Retrieves payins from the Finmo platform. |
| [Retrieve Payin](actions/retrieve-payin.md) | read | Finds a payin in Finmo by ID. |

### Payout

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payout](actions/create-payout.md) | create | Creates a new payout in Finmo. |
| [List Payouts](actions/list-payouts.md) | read | Retrieves payouts from the Finmo platform. |
| [Retrieve Payout](actions/retrieve-payout.md) | read | Finds a payout in Finmo by ID. |

### Payout Beneficiary

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payout Beneficiary](actions/create-payout-beneficiary.md) | create | Creates a new payout beneficiary in Finmo. |
| [List Payout Beneficiaries](actions/list-payout-beneficiaries.md) | read | Retrieves payout beneficiaries from the Finmo platform. |

### Payout Sender

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payout Sender](actions/create-payout-sender.md) | create | Creates a new payout sender in Finmo. |
| [List Payout Senders](actions/list-payout-senders.md) | read | Retrieves payout senders from the Finmo platform. |

### Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Create Refund](actions/create-refund.md) | create | Creates a new refund in Finmo. |
| [List Refunds](actions/list-refunds.md) | read | Retrieves refunds from the Finmo platform. |
| [Retrieve Refund](actions/retrieve-refund.md) | read | Finds a refund in Finmo by ID. |

### Virtual Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Virtual Account](actions/create-virtual-account.md) | create | Creates a new virtual account in Finmo. |
| [Delete Virtual Account](actions/delete-virtual-account.md) | delete | Deletes an existing virtual account from Finmo. |
| [Get Virtual Account](actions/get-virtual-account.md) | read | Finds a virtual account in Finmo by ID. |
| [List Virtual Accounts](actions/list-virtual-accounts.md) | read | Retrieves virtual accounts from the Finmo platform. |

### Wallet

| Action | Operation | Description |
| --- | --- | --- |
| [List Wallets](actions/list-wallets.md) | read | Retrieves wallets from the Finmo platform. |

