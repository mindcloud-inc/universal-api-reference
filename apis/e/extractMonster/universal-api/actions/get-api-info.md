# Extract Monster: Get API Info

Retrieves API information from Extract Monster.

```
POST https://connect.mindcloud.co/v2/universal/apps/extractMonster/actions/get-api-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extract Monster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extractMonster/actions/get-api-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extractMonster/actions/get-api-info/run', {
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
      "endpoints": [
        "string"
      ],
      "message": "string",
      "supportedFormats": {},
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | High-level API description. |
| `endpoints` | array<string> | Advertised API endpoints. |
| `message` | string | Service display name. |
| `supportedFormats` | object | Supported input formats grouped by media type. |
| `version` | string | Provider API version. |

## Native endpoint

Through the native Extract Monster API, this operation is `GET /` (base URL `https://api.extract.monster`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-info.md) for the provider-specific parameters and requirements.

