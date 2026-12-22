# Hygraph: Get Asset

Retrieves an asset from Hygraph.

```
POST https://connect.mindcloud.co/v2/universal/apps/hygraph/actions/get-asset/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hygraph `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hygraph/actions/get-asset/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hygraph/actions/get-asset/run', {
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
| `variables` | object | yes | Required variables: id. Optional: stage. Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "asset": {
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
| `data.asset` | object | Asset returned by the Hygraph Content API. |
| `data.asset.createdAt` | date | Asset creation timestamp. |
| `data.asset.fileName` | string | Asset file name. |
| `data.asset.handle` | string | Hygraph asset handle. |
| `data.asset.id` | string | Asset ID. |
| `data.asset.mimeType` | string | Asset MIME type. |
| `data.asset.size` | number | Asset size. |
| `data.asset.updatedAt` | date | Asset update timestamp. |
| `data.asset.url` | string | Asset URL. |
| `extensions` | object | Optional GraphQL response extensions. |

## Native endpoint

Through the native Hygraph API, this operation is `POST` (base URL `{{credentials.endpoint}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-asset.md) for the provider-specific parameters and requirements.

