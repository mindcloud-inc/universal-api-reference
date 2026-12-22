# Airlabs: Ping Airlabs

Retrieves API status details from Airlabs.

```
POST https://connect.mindcloud.co/v2/universal/apps/airlabs/actions/ping-airlabs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Airlabs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airlabs/actions/ping-airlabs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/airlabs/actions/ping-airlabs/run', {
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
      "request": {},
      "response": "string",
      "terms": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `request` | object | AirLabs request metadata. |
| `response` | string | Ping result returned by AirLabs. |
| `terms` | string | AirLabs terms text returned with the response. |

## Native endpoint

Through the native Airlabs API, this operation is `GET /ping` (base URL `https://airlabs.co/api/v9`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/ping-airlabs.md) for the provider-specific parameters and requirements.

