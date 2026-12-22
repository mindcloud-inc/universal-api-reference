# <img src="https://images.mindcloud.co/apps/icons/evoliz_1774017719152.png" alt="Evoliz logo" width="28" height="28"> Evoliz: Universal API

Manage clients, quotes, invoices, and sales documents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/evoliz/latest
- **Category:** Commerce / Accounting
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.evoliz.com
- **Vendor API docs:** https://evoliz.io/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Article](actions/get-article.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evoliz/actions/get-article/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "articleId": 1
  }
}'
```

## Actions (22)

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [Get Article](actions/get-article.md) | read | Retrieves an article from Evoliz. |
| [List Articles](actions/list-articles.md) | read | Retrieves articles from Evoliz. |
| [Update Article](actions/update-article.md) | update | Updates an existing article in Evoliz. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in Evoliz. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Evoliz. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Evoliz. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Evoliz. |

### Client Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client Contact](actions/create-client-contact.md) | create | Creates a new client contact in Evoliz. |
| [List Client Contacts](actions/list-client-contacts.md) | read | Retrieves client contacts from Evoliz. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Evoliz. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Evoliz. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Evoliz. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in Evoliz. |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quote](actions/create-quote.md) | create | Creates a new quote in Evoliz. |
| [Get Quote](actions/get-quote.md) | read | Retrieves a quote from Evoliz. |
| [List Quotes](actions/list-quotes.md) | read | Retrieves quotes from Evoliz. |
| [Send Quote](actions/send-quote.md) | update | Sends a quote by email from Evoliz. |
| [Update Quote](actions/update-quote.md) | update | Updates an existing quote in Evoliz. |

### Sale Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sale Order](actions/create-sale-order.md) | create | Creates a new sale order in Evoliz. |
| [Get Sale Order](actions/get-sale-order.md) | read | Retrieves a sale order from Evoliz. |
| [List Sale Orders](actions/list-sale-orders.md) | read | Retrieves sale orders from Evoliz. |
| [Update Sale Order](actions/update-sale-order.md) | update | Updates an existing sale order in Evoliz. |

