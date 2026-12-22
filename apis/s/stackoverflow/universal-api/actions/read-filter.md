# Stackoverflow: Read Filter

Retrieves specific filter details from Stackoverflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/stackoverflow/actions/read-filter/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stackoverflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stackoverflow/actions/read-filter/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stackoverflow/actions/read-filter/run', {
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
      "filter": "string",
      "filter_type": "string",
      "included_fields": [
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
| `filter` | string |  |
| `filter_type` | string |  |
| `included_fields` | array<string> |  |

## Native endpoint

Through the native Stackoverflow API, this operation is `GET /filters/[:filters]` (base URL `https://api.stackexchange.com/2.3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/read-filter.md) for the provider-specific parameters and requirements.

