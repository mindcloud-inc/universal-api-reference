# List Subsites with Microsoft SharePoint Online

## Endpoint

- **Method:** `GET`
- **Path:** `/v1.0/sites/{{siteId}}/sites`
- **Base URL:** `https://graph.microsoft.com`
- **Official documentation:** [List Subsites](https://learn.microsoft.com/en-us/graph/api/site-list-subsites?view=graph-rest-1.0)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `siteId` | path | `string` | yes | SharePoint site ID, for example contoso.sharepoint.com,siteCollectionId,siteId. |
