# Hygraph: Create Asset From Remote URL

Creates a new asset from a remote URL in Hygraph.

```
POST https://connect.mindcloud.co/v2/universal/apps/hygraph/actions/create-asset-from-remote-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hygraph `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hygraph/actions/create-asset-from-remote-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hygraph/actions/create-asset-from-remote-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables": "[object Object]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables` | object | yes | Required variables: uploadUrl. Optional: fileName. Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "createAsset": {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "fileName": "Ava Chen",
          "handle": "string",
          "id": "string",
          "mimeType": "string",
          "size": 1,
          "updatedAt": "2026-05-07T12:00:00.000Z",
          "url": "https://example.com"
        }
      },
      "extensions": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.createAsset` | object | Created asset returned by Hygraph. |
| `data.createAsset.createdAt` | date | Asset creation timestamp. |
| `data.createAsset.fileName` | string | Asset file name. |
| `data.createAsset.handle` | string | Hygraph asset handle. |
| `data.createAsset.id` | string | Asset ID. |
| `data.createAsset.mimeType` | string | Asset MIME type. |
| `data.createAsset.size` | number | Asset size. |
| `data.createAsset.updatedAt` | date | Asset update timestamp. |
| `data.createAsset.url` | string | Asset URL. |
| `extensions` | object | Optional GraphQL response extensions. |

## Native endpoint

Through the native Hygraph API, this operation is `POST` (base URL `{{credentials.endpoint}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-asset-from-remote-url.md) for the provider-specific parameters and requirements.

