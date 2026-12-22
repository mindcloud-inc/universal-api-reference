# <img src="https://t2.gstatic.com/faviconV2?client=SOCIAL&type=FAVICON&fallback_opts=TYPE,SIZE,URL&url=https://www.avalara.com/us/en/index.html&size=48" alt="Avalara AvaTax logo" width="28" height="28"> Avalara AvaTax: Universal API

Your end-to-end solution for tax compliance. Make tax calculation faster, easier, and more accurate.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/avalara/latest
- **Category:** Commerce / Accounting
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.avalara.com/us/en/products.html
- **Vendor API docs:** https://developer.avalara.com/api-reference/avatax/rest/v2/methods/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test Connection](actions/test-connection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avalara/actions/test-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Code Types

| Action | Operation | Description |
| --- | --- | --- |
| [List Tax Code Types](actions/list-tax-code-types.md) | read |  |

### Company Infos

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read |  |
| [Query Companies](actions/query-companies.md) | read |  |

### Countries

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read |  |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read |  |
| [Query Customers](actions/query-customers.md) | read |  |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item](actions/get-item.md) | read |  |
| [List Items By Company](actions/list-items-by-company.md) | read |  |

### Jurisdictions Hierarchy

| Action | Operation | Description |
| --- | --- | --- |
| [List Jurisdictions Hierarchy](actions/list-jurisdictions-hierarchy.md) | read |  |

### Nexus

| Action | Operation | Description |
| --- | --- | --- |
| [Get Nexus](actions/get-nexus.md) | read |  |
| [List Nexus By Company](actions/list-nexus-by-company.md) | read |  |

### Parameters

| Action | Operation | Description |
| --- | --- | --- |
| [List Parameters](actions/list-parameters.md) | read |  |

### Ping

| Action | Operation | Description |
| --- | --- | --- |
| [Test Connection](actions/test-connection.md) | read |  |

### Tax Authority Types

| Action | Operation | Description |
| --- | --- | --- |
| [List Tax Authority Types](actions/list-tax-authority-types.md) | read |  |

### Tax Rates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tax Code](actions/get-tax-code.md) | read |  |
| [List Tax Codes By Company](actions/list-tax-codes-by-company.md) | read |  |
| [Query Tax Codes](actions/query-tax-codes.md) | read |  |

### Tax Rules

| Action | Operation | Description |
| --- | --- | --- |
| [List Tax Rules](actions/list-tax-rules.md) | read |  |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transaction](actions/create-transaction.md) | create |  |
| [Get Transaction By Code](actions/get-transaction-by-code.md) | read |  |
| [Get Transaction By Id](actions/get-transaction-by-id.md) | read |  |
| [List Transactions By Company](actions/list-transactions-by-company.md) | read |  |

### Use Codes

| Action | Operation | Description |
| --- | --- | --- |
| [List Entity Use Codes](actions/list-entity-use-codes.md) | read |  |

