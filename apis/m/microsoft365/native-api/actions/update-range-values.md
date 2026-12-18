# Update Range Values with Microsoft 365

Updates worksheet range values in Microsoft 365.

## Endpoint

- **Method:** `PATCH`
- **Path:** `/v1.0/{{driveId.collection}}/{{driveId.resource}}/items/{{driveItemId}}/workbook/worksheets('{{worksheetName}}')/range(address='{{startCell}}\:{{endCell}}')`
- **Base URL:** `https://graph.microsoft.com`
- **API:** REST (skip pagination)
- **Official documentation:** [Update Range Values](https://learn.microsoft.com/en-us/graph/api/range-update?view=graph-rest-1.0)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `driveItemId` | path | `string` | yes | Drive item ID of the Excel workbook file. |
| `worksheetName` | path | `string` | yes | Worksheet name exactly as it appears in the workbook, such as Sheet1 or Summary. |
| `startCell` | path | `string` | yes | Top-left cell in the target range, such as A1. |
| `endCell` | path | `string` | yes | Bottom-right cell in the target range, such as B3. |
| `values` | body | `object` | yes | Two-dimensional JSON array of cell values to write into the target range. |
| `driveId` | path | `string` | no | For shared files, use parentReference.driveId from Get Shared Drive Item together with the item ID returned by that action. Omit for the signed-in user's OneDrive. |
