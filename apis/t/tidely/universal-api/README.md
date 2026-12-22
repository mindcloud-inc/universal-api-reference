# <img src="https://images.mindcloud.co/apps/icons/tidely_1774874580974.png" alt="Tidely logo" width="28" height="28"> Tidely: Universal API

Tidely helps businesses manage liquidity planning, cash flow forecasting, invoices, categories, scenarios, and plan values. This app wraps Tidely's public Open API for invoices and planning data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tidely/latest
- **Category:** Commerce / Accounting
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tidely.com
- **Vendor API docs:** https://faq.tidely.com/de/api-rechnungen

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Connection](actions/check-connection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tidely/actions/check-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Budgets

| Action | Operation | Description |
| --- | --- | --- |
| [Add To Existing Period Plan](actions/add-to-existing-period-plan.md) | create |  |
| [Create Base Scenario Plan](actions/create-base-scenario-plan.md) | create |  |
| [Create Daily Plan](actions/create-daily-plan.md) | create |  |
| [Create Daily Plans In Bulk](actions/create-daily-plans-in-bulk.md) | create |  |
| [Create Monthly Plan](actions/create-monthly-plan.md) | create |  |
| [Create Monthly Plans In Bulk](actions/create-monthly-plans-in-bulk.md) | create |  |
| [Create Plan](actions/create-plan.md) | create |  |
| [Create Plans In Bulk](actions/create-plans-in-bulk.md) | create |  |
| [Create Scenario Plan](actions/create-scenario-plan.md) | create |  |
| [Create Weekly Plan](actions/create-weekly-plan.md) | create |  |
| [Create Weekly Plans In Bulk](actions/create-weekly-plans-in-bulk.md) | create |  |
| [Delete Category Plans In Scenario](actions/delete-category-plans-in-scenario.md) | delete |  |
| [Delete Plans](actions/delete-plans.md) | delete |  |
| [Replace Period Plan](actions/replace-period-plan.md) | create |  |
| [Reset Scenario Plans For Category](actions/reset-scenario-plans-for-category.md) | delete |  |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories For Planned Transactions](actions/list-categories-for-planned-transactions.md) | read |  |
| [List Expense Categories](actions/list-expense-categories.md) | read |  |
| [List Income Categories](actions/list-income-categories.md) | read |  |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read |  |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Check Connection](actions/check-connection.md) | read |  |

### Credit Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Credit Note](actions/create-sales-credit-note.md) | create |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create |  |
| [Create Purchase Invoice](actions/create-purchase-invoice.md) | create |  |
| [Create Sales Invoice](actions/create-sales-invoice.md) | create |  |
| [Delete Invoice](actions/delete-invoice.md) | delete |  |
| [Mark Invoice Paid](actions/mark-invoice-paid.md) | update |  |
| [Update Invoice](actions/update-invoice.md) | update |  |
| [Void Invoice](actions/void-invoice.md) | update |  |

### Vendor Credits

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Credit Note](actions/create-purchase-credit-note.md) | create |  |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Get Scenario](actions/get-scenario.md) | read |  |
| [List Base Scenarios](actions/list-base-scenarios.md) | read |  |
| [List Scenarios](actions/list-scenarios.md) | read |  |

