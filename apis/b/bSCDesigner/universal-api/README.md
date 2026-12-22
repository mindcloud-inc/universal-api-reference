# <img src="https://images.mindcloud.co/apps/icons/bsc-designer-logo-white_1775500012279.png" alt="BSC Designer logo" width="28" height="28"> BSC Designer: Universal API

Cloud-based balanced scorecard and KPI management software for strategy execution, scorecards, indicators, and performance reporting.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bSCDesigner/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bscdesigner.com
- **Vendor API docs:** https://www.webbsc.com/swagger-ui.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Request Count Limit Info](actions/get-request-count-limit-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/get-request-count-limit-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Empty Document](actions/create-empty-document.md) | create |  |
| [Get Document Info](actions/get-document-info.md) | read |  |
| [List Documents](actions/list-documents.md) | read |  |

### Document Check Request

| Action | Operation | Description |
| --- | --- | --- |
| [Check Document Alerts And WEB SQL Indicators](actions/check-document-alerts-and-websql-indicators.md) | read |  |

### Document Download

| Action | Operation | Description |
| --- | --- | --- |
| [Download Raw Document Content](actions/download-raw-document-content.md) | read |  |

### Document Map

| Action | Operation | Description |
| --- | --- | --- |
| [List Document Maps](actions/list-document-maps.md) | read |  |

### Document Tree

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document Tree](actions/get-document-tree.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Document](actions/delete-document.md) | delete |  |
| [Update Document](actions/update-document.md) | update |  |

### Excel Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Excel Report](actions/get-excel-report.md) | read |  |

### Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get Indicator Info](actions/get-indicator-info.md) | read |  |

### Indicator Grouped Value

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Indicators Grouped Values](actions/get-all-indicators-grouped-values.md) | read |  |
| [Get All Indicators Grouped Values By Date Range](actions/get-all-indicators-grouped-values-by-date-range.md) | read |  |
| [Get Indicator Grouped Values](actions/get-indicator-grouped-values.md) | read |  |
| [Get Indicator Grouped Values By Date Range](actions/get-indicator-grouped-values-by-date-range.md) | read |  |

### Indicator Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Indicator Types](actions/get-indicator-types.md) | read |  |

### Indicator Value

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Indicator Values For Document](actions/get-all-indicator-values-for-document.md) | read |  |
| [Get Indicator Value](actions/get-indicator-value.md) | read |  |
| [Get Selected Indicator Values](actions/get-selected-indicator-values.md) | read |  |

### Indicator Values

| Action | Operation | Description |
| --- | --- | --- |
| [Get Indicator Values At Date](actions/get-indicator-values-at-date.md) | read |  |

### Initiative Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Initiative Statuses](actions/list-initiative-statuses.md) | read |  |

### Kpi

| Action | Operation | Description |
| --- | --- | --- |
| [List KPIs](actions/list-kpis.md) | read |  |

### Kpi Tree

| Action | Operation | Description |
| --- | --- | --- |
| [List KPI Tree](actions/list-kpi-tree.md) | read |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Info](actions/get-organization-info.md) | read |  |

### Scorecards

| Action | Operation | Description |
| --- | --- | --- |
| [Balance Scorecard](actions/balance-scorecard.md) | update |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Indicator Initiative](actions/create-indicator-initiative.md) | create |  |
| [Delete Indicator Baseline At Date](actions/delete-indicator-baseline-at-date.md) | delete |  |
| [Delete Indicator Initiative](actions/delete-indicator-initiative.md) | delete |  |
| [Delete Indicator Max At Date](actions/delete-indicator-max-at-date.md) | delete |  |
| [Delete Indicator Min At Date](actions/delete-indicator-min-at-date.md) | delete |  |
| [Delete Indicator Score At Date](actions/delete-indicator-score-at-date.md) | delete |  |
| [Delete Indicator Target At Date](actions/delete-indicator-target-at-date.md) | delete |  |
| [Delete Indicator Values At Date](actions/delete-indicator-values-at-date.md) | delete |  |
| [Get Indicator Initiative](actions/get-indicator-initiative.md) | read |  |
| [Get Request Count Limit Info](actions/get-request-count-limit-info.md) | read |  |
| [List Indicator Initiatives](actions/list-indicator-initiatives.md) | read |  |
| [Set Indicator Info](actions/set-indicator-info.md) | update |  |
| [Set Indicator Values](actions/set-indicator-values.md) | update |  |
| [Set Selected Indicator Values](actions/set-selected-indicator-values.md) | update |  |
| [Update Indicator Initiative](actions/update-indicator-initiative.md) | update |  |

