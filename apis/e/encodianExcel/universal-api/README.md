# <img src="https://images.mindcloud.co/apps/icons/encodian_1777473716979.jpeg" alt="Encodian - Excel logo" width="28" height="28"> Encodian - Excel: Universal API

Encodian Flowr Excel connector for creating, merging, securing, parsing, and manipulating Microsoft Excel and CSV files through Encodian's document automation API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/encodianExcel/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.encodian.com/product/flowr/
- **Vendor API docs:** https://learn.microsoft.com/en-gb/connectors/encodianexcel/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [CSV - Parse](actions/csv-parse.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianExcel/actions/csv-parse/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileContent": "bmFtZSxhbW91bnQKQWxpY2UsMTAKQm9iLDIwCg=="
  }
}'
```

## Actions (19)

### Csv

| Action | Operation | Description |
| --- | --- | --- |
| [CSV - Parse](actions/csv-parse.md) | read | Parses a CSV file into JSON in Encodian - Excel. |

### Excel

| Action | Operation | Description |
| --- | --- | --- |
| [Excel - Add Rows](actions/add-rows-to-excel.md) | update | Adds rows to an Excel file in Encodian - Excel. |
| [Excel - Delete Worksheets](actions/delete-excel-worksheets.md) | delete | Deletes worksheets from an Excel file in Encodian - Excel. |
| [Excel - Delete Rows](actions/delete-rows-from-excel.md) | delete | Deletes rows from an Excel file in Encodian - Excel. |
| [Excel - Add Image Header or Footer](actions/excel-add-image-header-or-footer.md) | update | Adds an image header or footer to an Excel file in Encodian - Excel. |
| [Excel - Add Text Header or Footer](actions/excel-add-text-headers-and-footers.md) | update | Adds a text header or footer to an Excel file in Encodian - Excel. |
| [Excel - Remove Headers and Footers](actions/excel-remove-headers-and-footers.md) | delete | Removes headers and footers from an Excel file in Encodian - Excel. |
| [Excel - Replace Text](actions/excel-replace-text.md) | update | Finds and replaces text in an Excel file in Encodian - Excel. |
| [Excel - Separate Worksheets](actions/excel-separate-worksheets.md) | update | Separates worksheets into individual files in Encodian - Excel. |
| [Excel - Add Text Watermark](actions/excel-watermark-text.md) | update | Adds a text watermark to an Excel file in Encodian - Excel. |
| [Excel - Remove Text Watermark](actions/excel-watermark-text-remove.md) | delete | Removes text watermarks from an Excel file in Encodian - Excel. |
| [Excel - Extract Worksheets](actions/extract-excel-worksheets.md) | read | Extracts worksheets from an Excel file in Encodian - Excel. |
| [Excel - Extract Rows](actions/get-rows-from-excel.md) | read | Retrieves rows from an Excel file in Encodian - Excel. |
| [Excel - Merge Files](actions/merge-array-of-excel-documents.md) | update | Merges Excel files into one file in Encodian - Excel. |
| [Excel - Merge Rows](actions/merge-excel-rows.md) | update | Merges rows from Excel files into one worksheet in Encodian - Excel. |
| [Excel - Populate](actions/populate-excel.md) | update | Populates an Excel workbook with JSON data in Encodian - Excel. |
| [Excel - Secure](actions/secure-excel.md) | update | Secures and protects an Excel file in Encodian - Excel. |
| [Excel - Unlock](actions/unlock-excel.md) | delete | Unlocks an Excel file in Encodian - Excel. |
| [Excel - Update Rows](actions/update-rows-in-excel.md) | update | Updates rows in an Excel file in Encodian - Excel. |

