# 1minAI: Upload asset

Uploads an asset file to 1minAI.

```
POST https://connect.mindcloud.co/v2/universal/apps/minAI/actions/upload-asset/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 1minAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/minAI/actions/upload-asset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "asset": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/minAI/actions/upload-asset/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "asset": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `asset` | file | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asset": {},
      "fileContent": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asset` | object |  |
| `fileContent` | object |  |

## Native endpoint

Through the native 1minAI API, this operation is `POST /api/assets` (base URL `https://api.1min.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-asset.md) for the provider-specific parameters and requirements.

