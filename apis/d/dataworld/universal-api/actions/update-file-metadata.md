# data.world: Update File Description and Labels

Updates file descriptions and labels in data.world.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataworld/actions/update-file-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a data.world `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataworld/actions/update-file-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataworld/actions/update-file-metadata/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "file": "string",
      "labels": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `file` | string |  |
| `labels[]` | string |  |

## Native endpoint

Through the native data.world API, this operation is `PATCH /datasets/{owner}/{id}/files/{file}/metadata` (base URL `https://api.data.world/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-file-metadata.md) for the provider-specific parameters and requirements.

