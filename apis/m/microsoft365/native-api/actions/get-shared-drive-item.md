# Get Shared Drive Item with Microsoft 365

## Endpoint

- **Method:** `GET`
- **Path:** `/v1.0/shares/:sharingUrl/driveItem?$select=id,name,webUrl,parentReference`
- **Base URL:** `https://graph.microsoft.com`
- **API:** REST (skip pagination)
- **Official documentation:** [Get Shared Drive Item](https://learn.microsoft.com/en-us/graph/api/shares-get?view=graph-rest-1.0)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `sharingUrl` | path | `string` | yes | Full OneDrive or SharePoint HTTPS sharing URL from Copy link. Pass the complete URL, including its query string, without encoding it. |
