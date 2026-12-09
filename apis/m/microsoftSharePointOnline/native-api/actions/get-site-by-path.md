# Get Site By Path with Microsoft SharePoint Online

## Endpoint

- **Method:** `GET`
- **Path:** `/v1.0/sites/{{hostname}}:/{{relativePath}}`
- **Base URL:** `https://graph.microsoft.com`
- **Official documentation:** [Get Site By Path](https://learn.microsoft.com/en-us/graph/api/site-getbypath?view=graph-rest-1.0)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `hostname` | path | `string` | yes | SharePoint site collection hostname, for example contoso.sharepoint.com. |
| `relativePath` | path | `string` | yes | Server-relative site path, for example sites/TeamSite. |
