# <img src="https://images.mindcloud.co/apps/icons/opn-omise-icon-32_1775745185032.png" alt="OPN logo" width="28" height="28"> OPN: Universal API

Create and manage charges, customers, disputes, links, recipients, schedules, refunds, and transfers in OPN's server-side payments API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oPN/latest
- **Category:** Commerce
- **Actions:** 113
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.omise.co
- **Vendor API docs:** https://docs.omise.co

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Balance](actions/get-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oPN/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (113)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Account API Versions](actions/list-account-api-versions.md) | read | Retrieves a list of account API versions from OPN. |
| [Update Account](actions/update-account.md) | update | Updates existing account details in OPN. |
| [Update Account API Version](actions/update-account-api-version.md) | update | Updates the account API version in OPN. |

### Audit

| Action | Operation | Description |
| --- | --- | --- |
| [Search Audits](actions/search-audits.md) | read | Finds audit records in OPN by search criteria. |

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read | Retrieves account balance details from OPN. |

### Capability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Capability](actions/get-capability.md) | read | Retrieves account capability details from OPN. |

### Card

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Customer Card](actions/delete-customer-card.md) | delete | Deletes an existing customer card from OPN. |
| [Get Customer Card](actions/get-customer-card.md) | read | Retrieves details for a customer card from OPN. |
| [List Customer Cards](actions/list-customer-cards.md) | read | Retrieves a list of cards for a customer from OPN. |
| [Update Customer Card](actions/update-customer-card.md) | update | Updates an existing customer card in OPN. |

### Chain

| Action | Operation | Description |
| --- | --- | --- |
| [Authorize Chain](actions/authorize-chain.md) | update | Authorizes an existing chain in OPN. |
| [Get Chain](actions/get-chain.md) | read | Retrieves details for a chain from OPN. |
| [Get Chain Account](actions/get-chain-account.md) | read | Retrieves account details for a chain from OPN. |
| [List Chain Keys](actions/list-chain-keys.md) | read | Retrieves a list of keys for a chain from OPN. |
| [List Chains](actions/list-chains.md) | read | Retrieves a list of chains from OPN. |
| [Revoke Chain](actions/revoke-chain.md) | update | Revokes an existing chain in OPN. |

### Charge Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Charge Schedules](actions/list-charge-schedules.md) | read | Retrieves a list of charge Schedules from OPN. |
| [Search Charge Schedules](actions/search-charge-schedules.md) | read | Finds charge Schedules in OPN by search criteria. |

### Charges

| Action | Operation | Description |
| --- | --- | --- |
| [Capture Charge](actions/capture-charge.md) | update | Captures an existing charge in OPN. |
| [Create Charge](actions/create-charge.md) | create | Creates a new charge in OPN. |
| [Expire Charge](actions/expire-charge.md) | update | Expires an existing charge in OPN. |
| [Get Charge](actions/get-charge.md) | read | Retrieves details for a charge from OPN. |
| [List Charges](actions/list-charges.md) | read | Retrieves a list of charges from OPN. |
| [List Link Charges](actions/list-link-charges.md) | read | Retrieves a list of charges for a link from OPN. |
| [Mark Charge As Failed](actions/mark-charge-as-failed.md) | update | Marks an existing charge as failed in OPN. |
| [Mark Charge As Paid](actions/mark-charge-as-paid.md) | update | Marks an existing charge as paid in OPN. |
| [Reverse Charge](actions/reverse-charge.md) | update | Reverses an existing charge in OPN. |
| [Search Charges](actions/search-charges.md) | read | Finds charges in OPN by search criteria. |
| [Update Charge](actions/update-charge.md) | update | Updates an existing charge in OPN. |

### Consent

| Action | Operation | Description |
| --- | --- | --- |
| [Update Consent](actions/update-consent.md) | update | Updates existing consent details in OPN. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in OPN. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from OPN. |
| [Get Customer](actions/get-customer.md) | read | Retrieves details for a customer from OPN. |
| [List Customers](actions/list-customers.md) | read | Retrieves a list of customers from OPN. |
| [Search Customers](actions/search-customers.md) | read | Finds customers in OPN by search criteria. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in OPN. |

### Disputes

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Dispute](actions/accept-dispute.md) | update | Accepts an existing dispute in OPN. |
| [Close Dispute](actions/close-dispute.md) | update | Closes an existing dispute in OPN. |
| [Create Dispute](actions/create-dispute.md) | create | Creates a new dispute in OPN. |
| [Get Dispute](actions/get-dispute.md) | read | Retrieves details for a dispute from OPN. |
| [List Closed Disputes](actions/list-closed-disputes.md) | read | Retrieves a list of closed Disputes from OPN. |
| [List Disputes](actions/list-disputes.md) | read | Retrieves a list of disputes from OPN. |
| [List Open Disputes](actions/list-open-disputes.md) | read | Retrieves a list of open Disputes from OPN. |
| [List Pending Disputes](actions/list-pending-disputes.md) | read | Retrieves a list of pending Disputes from OPN. |
| [Search Disputes](actions/search-disputes.md) | read | Finds disputes in OPN by search criteria. |
| [Update Dispute](actions/update-dispute.md) | update | Updates an existing dispute in OPN. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dispute Document](actions/create-dispute-document.md) | create | Creates a new document for a dispute in OPN. |
| [Delete Dispute Document](actions/delete-dispute-document.md) | delete | Deletes an existing dispute document from OPN. |
| [Get Dispute Document](actions/get-dispute-document.md) | read | Retrieves details for a dispute document from OPN. |
| [List Dispute Documents](actions/list-dispute-documents.md) | read | Retrieves a list of documents for a dispute from OPN. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves details for an event from OPN. |
| [List Events](actions/list-events.md) | read | Retrieves a list of events from OPN. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Charge Events](actions/list-charge-events.md) | read | Retrieves a list of events for a charge from OPN. |

### Forex

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forex Rate](actions/get-forex-rate.md) | read | Retrieves a forex rate from OPN. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Link](actions/create-link.md) | create | Creates a new link in OPN. |
| [Delete Link](actions/delete-link.md) | delete | Deletes an existing link from OPN. |
| [Get Link](actions/get-link.md) | read | Retrieves details for a link from OPN. |
| [List Links](actions/list-links.md) | read | Retrieves a list of links from OPN. |
| [Search Links](actions/search-links.md) | read | Finds links in OPN by search criteria. |

### Linked Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Linked Account](actions/create-linked-account.md) | create | Creates a new linked Account in OPN. |
| [Delete Linked Account](actions/delete-linked-account.md) | delete | Deletes an existing linked Account from OPN. |
| [Get Linked Account](actions/get-linked-account.md) | read | Retrieves details for a linked Account from OPN. |
| [List Linked Accounts](actions/list-linked-accounts.md) | read | Retrieves a list of linked Accounts from OPN. |
| [Search Linked Accounts](actions/search-linked-accounts.md) | read | Finds linked Accounts in OPN by search criteria. |

### Mfa Confirmation

| Action | Operation | Description |
| --- | --- | --- |
| [Create MFA Confirmation](actions/create-mfa-confirmation.md) | create | Creates a new MFA confirmation in OPN. |

### Occurrence

| Action | Operation | Description |
| --- | --- | --- |
| [Get Occurrence](actions/get-occurrence.md) | read | Retrieves details for a schedule occurrence from OPN. |
| [List Schedule Occurrences](actions/list-schedule-occurrences.md) | read | Retrieves a list of occurrences for a schedule from OPN. |

### Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Get Receipt](actions/get-receipt.md) | read | Retrieves details for a receipt from OPN. |
| [List Receipts](actions/list-receipts.md) | read | Retrieves a list of receipts from OPN. |
| [Search Receipts](actions/search-receipts.md) | read | Finds receipts in OPN by search criteria. |

### Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recipient](actions/create-recipient.md) | create | Creates a new recipient in OPN. |
| [Delete Recipient](actions/delete-recipient.md) | delete | Deletes an existing recipient from OPN. |
| [Get Recipient](actions/get-recipient.md) | read | Retrieves details for a recipient from OPN. |
| [List Recipients](actions/list-recipients.md) | read | Retrieves a list of recipients from OPN. |
| [Search Recipients](actions/search-recipients.md) | read | Finds recipients in OPN by search criteria. |
| [Update Recipient](actions/update-recipient.md) | update | Updates an existing recipient in OPN. |
| [Verify Recipient](actions/verify-recipient.md) | update | Verifies an existing recipient in OPN. |

### Refunds

| Action | Operation | Description |
| --- | --- | --- |
| [Create Charge Refund](actions/create-charge-refund.md) | create | Creates a new refund for a charge in OPN. |
| [Get Charge Refund](actions/get-charge-refund.md) | read | Retrieves details for a charge refund from OPN. |
| [List Charge Refunds](actions/list-charge-refunds.md) | read | Retrieves a list of refunds for a charge from OPN. |
| [List Refunds](actions/list-refunds.md) | read | Retrieves a list of refunds from OPN. |
| [Search Refunds](actions/search-refunds.md) | read | Finds refunds in OPN by search criteria. |

### Routing Group Rule

| Action | Operation | Description |
| --- | --- | --- |
| [List Routing Group Rules](actions/list-routing-group-rules.md) | read | Retrieves a list of routing Group Rules from OPN. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Create Schedule](actions/create-schedule.md) | create | Creates a new schedule in OPN. |
| [Delete Schedule](actions/delete-schedule.md) | delete | Deletes an existing schedule from OPN. |
| [Get Schedule](actions/get-schedule.md) | read | Retrieves details for a schedule from OPN. |
| [List Customer Schedules](actions/list-customer-schedules.md) | read | Retrieves a list of schedules for a customer from OPN. |
| [List Recipient Schedules](actions/list-recipient-schedules.md) | read | Retrieves a list of schedules for a recipient from OPN. |
| [List Schedules](actions/list-schedules.md) | read | Retrieves a list of schedules from OPN. |

### Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Schema](actions/get-api-schema.md) | read | Retrieves the API schema from OPN. |

### Search

| Action | Operation | Description |
| --- | --- | --- |
| [Global Search](actions/global-search.md) | read | Finds records across OPN resources by search query. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [Create Source](actions/create-source.md) | create | Creates a new source in OPN. |
| [Get Source](actions/get-source.md) | read | Retrieves details for a source from OPN. |

### Sub Merchant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sub Merchant](actions/create-sub-merchant.md) | create | Creates a new sub Merchant in OPN. |
| [List Sub Merchants](actions/list-sub-merchants.md) | read | Retrieves a list of sub Merchants from OPN. |
| [Search Sub Merchants](actions/search-sub-merchants.md) | read | Finds sub Merchants in OPN by search criteria. |

### System Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get System Info](actions/get-system-info.md) | read | Retrieves system information details from OPN. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves details for a transaction from OPN. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves a list of transactions from OPN. |

### Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transfer](actions/create-transfer.md) | create | Creates a new transfer in OPN. |
| [Delete Transfer](actions/delete-transfer.md) | delete | Deletes an existing transfer from OPN. |
| [Get Transfer](actions/get-transfer.md) | read | Retrieves details for a transfer from OPN. |
| [List Transfers](actions/list-transfers.md) | read | Retrieves a list of transfers from OPN. |
| [Mark Transfer As Paid](actions/mark-transfer-as-paid.md) | update | Marks an existing transfer as paid in OPN. |
| [Mark Transfer As Sent](actions/mark-transfer-as-sent.md) | update | Marks an existing transfer as sent in OPN. |
| [Search Transfers](actions/search-transfers.md) | read | Finds transfers in OPN by search criteria. |
| [Update Transfer](actions/update-transfer.md) | update | Updates an existing transfer in OPN. |

### Transfer Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Transfer Schedules](actions/list-transfer-schedules.md) | read | Retrieves a list of transfer Schedules from OPN. |
| [Search Transfer Schedules](actions/search-transfer-schedules.md) | read | Finds transfer Schedules in OPN by search criteria. |

### Webhook Secret

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Secret](actions/create-webhook-secret.md) | create | Creates a new webhook Secret in OPN. |
| [Delete Webhook Secret](actions/delete-webhook-secret.md) | delete | Deletes an existing webhook Secret from OPN. |
| [Get Webhook Secret](actions/get-webhook-secret.md) | read | Retrieves details for a webhook Secret from OPN. |
| [List Webhook Secrets](actions/list-webhook-secrets.md) | read | Retrieves a list of webhook Secrets from OPN. |

