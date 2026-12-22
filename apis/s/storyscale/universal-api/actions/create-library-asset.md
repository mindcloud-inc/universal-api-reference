# Storyscale: Create Library Asset



```
POST https://connect.mindcloud.co/v2/universal/apps/storyscale/actions/create-library-asset/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Storyscale `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storyscale/actions/create-library-asset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storyscale/actions/create-library-asset/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `assetDescription` | string | no | Description of the library asset. |
| `assetFriendlyName` | string | no | User-facing name for the library asset. |
| `assetTypeId` | number | no | The asset type for the new library asset. |
| `assetUrl` | string | no | Source URL for the library asset. |
| `coverImageUrl` | string | no | Cover image URL for the library asset. |
| `readingTime` | number | no | Estimated reading time for the asset. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "status": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Created library asset payload returned by Storyscale. |
| `status` | object | Top-level API status object. |

## Native endpoint

Through the native Storyscale API, this operation is `POST /v1/library/create` (base URL `https://prodapi.storyscale.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-library-asset.md) for the provider-specific parameters and requirements.

