# <img src="https://images.mindcloud.co/apps/icons/braintree_1773845262251.png" alt="Braintree logo" width="28" height="28"> Braintree: Universal API

Run Braintree payment, customer, subscription, and transaction workflows through the official Braintree GraphQL API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/braintree/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://developer.paypal.com/braintree/
- **Vendor API docs:** https://developer.paypal.com/braintree/graphql/reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Ping](actions/ping.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/braintree/actions/ping/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Client Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client Token](actions/create-client-token.md) | create | Creates a new client token in Braintree. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Braintree. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from Braintree. |
| [Search Customers](actions/search-customers.md) | read | Finds customers in Braintree by search criteria. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Braintree. |

### Query

| Action | Operation | Description |
| --- | --- | --- |
| [Ping](actions/ping.md) | read | Retrieves a ping response from Braintree. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Find Transaction](actions/find-transaction.md) | read | Retrieves a transaction from Braintree by ID. |
| [Search Transactions](actions/search-transactions.md) | read | Finds transactions in Braintree by search criteria. |

