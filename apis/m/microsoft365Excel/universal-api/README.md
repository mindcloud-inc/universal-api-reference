# <img src="https://images.mindcloud.co/apps/icons/microsoft-icon_1776116407266.png" alt="Microsoft 365 Excel logo" width="28" height="28"> Microsoft 365 Excel: Universal API

Access Microsoft 365 Excel workbook files through Microsoft Graph, including OneDrive-backed workbook, worksheet, and range operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoft365Excel/latest
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.microsoft.com/microsoft-365/excel
- **Vendor API docs:** https://learn.microsoft.com/en-us/graph/api/resources/excel?view=graph-rest-1.0

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Profile](actions/get-my-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Excel/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Chart

| Action | Operation | Description |
| --- | --- | --- |
| [Add Chart](actions/add-chart.md) | create | Creates a chart in a Microsoft 365 Excel worksheet. |
| [List Charts](actions/list-charts.md) | read | Retrieves charts from a worksheet in Microsoft 365 Excel. |

### Chart Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chart Image](actions/get-chart-image.md) | read | Retrieves a chart image from Microsoft 365 Excel. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [List Workbook Tables](actions/list-workbook-tables.md) | read | Retrieves tables from a Microsoft 365 Excel workbook. |

### Range

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Range](actions/clear-range.md) | update | Clears a worksheet range in Microsoft 365 Excel. |
| [Get Range](actions/get-range.md) | read | Retrieves a worksheet range from Microsoft 365 Excel. |
| [Get Used Range](actions/get-used-range.md) | read | Retrieves the used range from a Microsoft 365 Excel worksheet. |
| [Update Range Values](actions/update-range-values.md) | update | Updates worksheet range values in Microsoft 365 Excel. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [Create Table](actions/create-table.md) | create | Creates a table in a Microsoft 365 Excel worksheet. |
| [List Tables](actions/list-tables.md) | read | Retrieves tables from a worksheet in Microsoft 365 Excel. |

### Table Row

| Action | Operation | Description |
| --- | --- | --- |
| [Add Table Rows](actions/add-table-rows.md) | create | Adds rows to a Microsoft 365 Excel table. |
| [List Table Rows](actions/list-table-rows.md) | read | Retrieves rows from a Microsoft 365 Excel table. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read | Retrieves the signed-in Microsoft 365 user profile. |

### Workbook Application

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Workbook](actions/calculate-workbook.md) | update | Calculates formulas in a Microsoft 365 Excel workbook. |
| [Get Workbook Application](actions/get-workbook-application.md) | read | Retrieves workbook application details from Microsoft 365 Excel. |

### Workbook Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workbook Session](actions/create-workbook-session.md) | create | Creates a workbook session in Microsoft 365 Excel. |

### Workbooks

| Action | Operation | Description |
| --- | --- | --- |
| [Replace Workbook Contents](actions/replace-workbook-contents.md) | update | Replaces workbook file contents in Microsoft 365 Excel. |
| [Upload Workbook](actions/upload-workbook.md) | create | Uploads a workbook file to Microsoft 365 Excel. |

### Worksheet

| Action | Operation | Description |
| --- | --- | --- |
| [Create Worksheet in Workbook](actions/create-worksheet-in-workbook.md) | create | Creates a worksheet in a Microsoft 365 Excel workbook. |
| [Delete Worksheet](actions/delete-worksheet.md) | delete | Deletes a worksheet from a Microsoft 365 Excel workbook. |
| [Get Worksheet](actions/get-worksheet.md) | read | Retrieves a worksheet from a Microsoft 365 Excel workbook. |
| [List Worksheets](actions/list-worksheets.md) | read | Retrieves worksheets from a Microsoft 365 Excel workbook. |
| [Update Worksheet](actions/update-worksheet.md) | update | Updates a worksheet in a Microsoft 365 Excel workbook. |

