# Get Worksheet Used Range with Microsoft 365

Retrieves a worksheet's used range from Microsoft 365.

## Endpoint

- **Method:** `GET`
- **Path:** `/v1.0/{{driveId.collection}}/{{driveId.resource}}/items/{{driveItemId}}/workbook/worksheets('{{worksheetName}}')/usedRange()`
- **Base URL:** `https://graph.microsoft.com`
- **API:** REST (skip pagination)
- **Official documentation:** [Get Worksheet Used Range](https://learn.microsoft.com/en-us/graph/api/worksheet-usedrange?view=graph-rest-1.0)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `driveItemId` | path | `string` | yes | Microsoft Graph drive item ID for the Excel workbook. |
| `worksheetName` | path | `string` | yes | Name of the worksheet to read. |
| `driveId` | path | `string` | no | For shared files, use parentReference.driveId from Get Shared Drive Item together with the item ID returned by that action. Omit for the signed-in user's OneDrive. |
