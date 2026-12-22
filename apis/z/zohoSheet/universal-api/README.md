# <img src="https://images.mindcloud.co/apps/icons/zoho-sheet_1773348581567.png" alt="Zoho Sheet logo" width="28" height="28"> Zoho Sheet: Universal API

Create and manage Zoho Sheet workbooks, worksheets, tables, and spreadsheet content.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoSheet/latest
- **Category:** Content & Files / Storage
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sheet.zoho.com/
- **Vendor API docs:** https://www.zoho.com/sheet/help/api/v2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List All Workbooks](actions/list-all-workbooks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoSheet/actions/list-all-workbooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Add Records to Table](actions/add-records-to-table.md) | create | Adds records to a table in Zoho Sheet. |
| [Add Records to Worksheet](actions/add-records-to-worksheet.md) | create | Adds records to a worksheet in Zoho Sheet. |
| [Create Table](actions/create-table.md) | create | Creates a new table in Zoho Sheet. |
| [Delete Records from Table](actions/delete-records-from-table.md) | delete | Deletes records from a table in Zoho Sheet. |
| [Delete Records from Worksheet](actions/delete-records-from-worksheet.md) | delete | Deletes records from a worksheet in Zoho Sheet. |
| [Fetch Records from Table](actions/fetch-records-from-table.md) | read | Retrieves records from a table in Zoho Sheet. |
| [Fetch Records from Worksheet](actions/fetch-records-from-worksheet.md) | read | Retrieves records from a worksheet in Zoho Sheet. |
| [List All Tables](actions/list-all-tables.md) | read | Retrieves tables from a Zoho Sheet workbook. |
| [Update Records in Table](actions/update-records-in-table.md) | update | Updates records in a table in Zoho Sheet. |
| [Update Records in Worksheet](actions/update-records-in-worksheet.md) | update | Updates records in a worksheet in Zoho Sheet. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Workbook](actions/copy-workbook.md) | create | Creates a copy of a workbook in Zoho Sheet. |
| [Create Workbook](actions/create-workbook.md) | create | Creates a new workbook in Zoho Sheet. |
| [Find](actions/find.md) | read | Finds matching content in Zoho Sheet. |
| [Find and Replace](actions/find-and-replace.md) | update | Finds and replaces matching content in Zoho Sheet. |
| [Get Content of Range](actions/get-content-of-range.md) | read | Retrieves the content of a range in Zoho Sheet. |
| [Get Used Area](actions/get-used-area.md) | read | Retrieves the used area of a worksheet in Zoho Sheet. |
| [List All Workbooks](actions/list-all-workbooks.md) | read | Retrieves all workbooks from Zoho Sheet. |
| [Set Content to Range](actions/set-content-to-range.md) | update | Updates the content of a range in Zoho Sheet. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Worksheet](actions/create-worksheet.md) | create | Creates a new worksheet in Zoho Sheet. |
| [Delete Worksheet](actions/delete-worksheet.md) | delete | Deletes an existing worksheet from Zoho Sheet. |
| [List All Worksheets](actions/list-all-worksheets.md) | read | Retrieves worksheets from a Zoho Sheet workbook. |
| [Rename Worksheet](actions/rename-worksheet.md) | update | Renames an existing worksheet in Zoho Sheet. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List All Templates](actions/list-all-templates.md) | read | Retrieves all templates from Zoho Sheet. |

