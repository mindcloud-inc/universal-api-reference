# TrueLayer: Get Data Info

Retrieves Data API user info from TrueLayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/get-data-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TrueLayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/get-data-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/get-data-info/run', {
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
      "addresses": [
        {}
      ],
      "emails": [
        "ava@example.com"
      ],
      "full_name": "Ava Chen",
      "phones": [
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
| `addresses` | array<object> |  |
| `emails` | array<string> |  |
| `full_name` | string |  |
| `phones` | array<string> |  |

## Native endpoint

Through the native TrueLayer API, this operation is `GET /data/v1/info` (base URL `https://api.truelayer-sandbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-data-info.md) for the provider-specific parameters and requirements.

