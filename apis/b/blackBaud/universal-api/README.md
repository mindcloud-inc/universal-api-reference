# <img src="https://images.mindcloud.co/apps/icons/blackbaud-logo_1786039281632.png" alt="BlackBaud logo" width="28" height="28"> BlackBaud: Universal API

Blackbaud Altru SKY API integration for read-only sales, transactions, and customer data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/blackBaud/latest
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.blackbaud.com/
- **Vendor API docs:** https://developer.blackbaud.com/skyapi/docs/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Execute Ad-hoc Query Inline](actions/execute-ad-hoc-query-inline.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/execute-ad-hoc-query-inline/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query_view_id": "string",
    "select_fields[]": [
      "string"
    ]
  }
}'
```

## Actions (25)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Action](actions/get-action.md) | read |  |
| [Get Actions](actions/get-actions.md) | read |  |
| [Get Constituent Actions](actions/get-constituent-actions.md) | read |  |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read |  |
| [Get Campaigns](actions/get-campaigns.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Constituent](actions/get-constituent.md) | read |  |
| [Get Constituents](actions/get-constituents.md) | read |  |
| [Search Constituents](actions/search-constituents.md) | read |  |
| [Search Constituents Duplicate](actions/search-constituents-duplicate.md) | read |  |
| [Search For A Constituent](actions/search-for-a-constituent.md) | read |  |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read |  |

### Event Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Categories](actions/get-event-categories.md) | read |  |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Events](actions/get-events.md) | read |  |

### Fund

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fund](actions/get-fund.md) | read |  |
| [Get Funds](actions/get-funds.md) | read |  |

### Gift

| Action | Operation | Description |
| --- | --- | --- |
| [Get Gift](actions/get-gift.md) | read |  |
| [Get Gifts](actions/get-gifts.md) | read |  |

### Order Patron View

| Action | Operation | Description |
| --- | --- | --- |
| [View Order Patron](actions/view-order-patron.md) | read |  |

### Order Ticket Detail

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Ticket Details](actions/list-order-ticket-details.md) | read |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Delivery Information](actions/get-order-delivery-information.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Ad-hoc Query Inline](actions/execute-ad-hoc-query-inline.md) | read |  |
| [Get Ad-hoc Query Definition](actions/get-ad-hoc-query-definition.md) | read |  |

### Phone Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Phone Types](actions/get-phone-types.md) | read |  |

### Revenue Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Search Revenue Transactions](actions/search-revenue-transactions.md) | read |  |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Order Tickets Without Refunds](actions/list-sales-order-tickets-without-refunds.md) | read |  |

