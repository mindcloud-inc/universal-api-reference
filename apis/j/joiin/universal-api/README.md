# <img src="https://images.mindcloud.co/apps/icons/joiin_1774894087446.png" alt="Joiin logo" width="28" height="28"> Joiin: Universal API

Manage companies and generate consolidated financial reports

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/joiin/latest
- **Category:** Commerce / Accounting
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.joiin.co/
- **Vendor API docs:** https://app.joiin.co/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Companies](actions/list-companies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/joiin/actions/list-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Balance Sheet Report

| Action | Operation | Description |
| --- | --- | --- |
| [Run Balance Sheet Report](actions/run-balance-sheet-report.md) | read | Retrieves a balance sheet report from Joiin. |

### Cashflow Report

| Action | Operation | Description |
| --- | --- | --- |
| [Run Cashflow Report](actions/run-cashflow-report.md) | read | Retrieves a cashflow report from Joiin. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a company in Joiin. |
| [Delete Company](actions/delete-company.md) | delete | Deletes an existing company from Joiin. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from Joiin. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in Joiin. |

### Custom Report

| Action | Operation | Description |
| --- | --- | --- |
| [Run Custom Report](actions/run-custom-report.md) | read | Retrieves a custom report from Joiin. |

### Profit And Loss Report

| Action | Operation | Description |
| --- | --- | --- |
| [Run Profit and Loss Report](actions/run-profit-and-loss-report.md) | read | Retrieves a profit and loss report from Joiin. |

### Trial Balance Report

| Action | Operation | Description |
| --- | --- | --- |
| [Run Trial Balance Report](actions/run-trial-balance-report.md) | read | Retrieves a trial balance report from Joiin. |

