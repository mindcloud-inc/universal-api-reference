# List List Columns with Microsoft SharePoint Online

## Endpoint

- **Method:** `GET`
- **Path:** `/v1.0/sites/{{siteId}}/lists/{{listId}}/columns`
- **Base URL:** `https://graph.microsoft.com`
- **Official documentation:** [List List Columns](https://learn.microsoft.com/en-us/graph/api/list-list-columns?view=graph-rest-1.0)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `siteId` | path | `string` | yes | SharePoint site ID, for example contoso.sharepoint.com,siteCollectionId,siteId. |
| `listId` | path | `string` | yes | SharePoint list ID or display name. |
