# Download File with Microsoft 365

Downloads a file from Microsoft 365.

## Endpoint

- **Method:** `GET`
- **Path:** `/v1.0/{{driveId.collection}}/{{driveId.resource}}/items/:itemId/content`
- **Base URL:** `https://graph.microsoft.com`
- **API:** REST (skip pagination)
- **Official documentation:** [Download File](https://learn.microsoft.com/en-us/graph/api/driveitem-get-content?view=graph-rest-1.0)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `itemId` | path | `string` | yes | Drive item ID of the file to download. |
| `driveId` | path | `string` | no | For shared files, use parentReference.driveId from Get Shared Drive Item together with the item ID returned by that action. Omit for the signed-in user's OneDrive. |
