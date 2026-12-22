# <img src="https://images.mindcloud.co/apps/icons/calculoid_1776880347359.png" alt="Calculoid logo" width="28" height="28"> Calculoid: Universal API

Calculoid is a web calculator builder for creating, publishing, analyzing, and integrating interactive calculators.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/calculoid/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.calculoid.com/
- **Vendor API docs:** https://www.calculoid.com/documentation-new

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Calculator](actions/get-calculator.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/get-calculator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "calculatorId": "109359"
  }
}'
```

## Actions (26)

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Table](actions/create-table.md) | create |  |
| [Delete Table](actions/delete-table.md) | delete |  |
| [Get Table](actions/get-table.md) | read |  |
| [List Tables](actions/list-tables.md) | read |  |
| [Update Table](actions/update-table.md) | update |  |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Submission](actions/delete-submission.md) | delete |  |
| [Get Result](actions/get-result.md) | read |  |
| [Get Submission](actions/get-submission.md) | read |  |
| [List Calculator Results](actions/list-calculator-results.md) | read |  |
| [List Submissions](actions/list-submissions.md) | read |  |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Calculator](actions/copy-calculator.md) | create |  |
| [Delete Calculator](actions/delete-calculator.md) | delete |  |
| [Get Calculator](actions/get-calculator.md) | read |  |
| [Import Calculator](actions/import-calculator.md) | create |  |
| [List Calculators](actions/list-calculators.md) | read |  |
| [Rate Calculator](actions/rate-calculator.md) | update |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Geo IP](actions/get-geo-ip.md) | read |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Calculator Report](actions/get-calculator-report.md) | read |  |
| [List Statistic Domains](actions/list-statistic-domains.md) | read |  |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read |  |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Calculator Templates](actions/list-calculator-templates.md) | read |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field Option](actions/create-field-option.md) | create |  |
| [Delete Field](actions/delete-field.md) | delete |  |
| [Delete Field Option](actions/delete-field-option.md) | delete |  |
| [List Languages](actions/list-languages.md) | read |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [List Calculator Webhooks](actions/list-calculator-webhooks.md) | read |  |

