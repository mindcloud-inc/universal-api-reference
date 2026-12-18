# Microsoft 365: Get Shared Drive Item



```
GET https://connect.mindcloud.co/v1/universal/microsoft365/latest/actions/get-shared-drive-item
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Microsoft 365 `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/microsoft365/latest/actions/get-shared-drive-item?connectionId=$CONNECTION_ID&sharingUrl=https%3A%2F%2Fexample.com" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  "sharingUrl": "https://example.com"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/microsoft365/latest/actions/get-shared-drive-item?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as query string parameters ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sharingUrl` | string | yes | Full OneDrive or SharePoint HTTPS sharing URL from Copy link. Pass the complete URL, including its query string, without encoding it. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "Ava Chen",
      "parentReference": {
        "driveId": "string",
        "driveType": "string",
        "id": "string",
        "name": "Ava Chen",
        "path": "string",
        "siteId": "string"
      },
      "webUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `name` | string |  |
| `parentReference` | object |  |
| `parentReference.driveId` | string |  |
| `parentReference.driveType` | string |  |
| `parentReference.id` | string |  |
| `parentReference.name` | string |  |
| `parentReference.path` | string |  |
| `parentReference.siteId` | string |  |
| `webUrl` | string |  |

## Native endpoint

Through the native Microsoft 365 API, this operation is `GET /v1.0/shares/:sharingUrl/driveItem?$select=id,name,webUrl,parentReference` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-shared-drive-item.md) for the provider-specific parameters and requirements.

