# Ipregistry: Parse Origin User Agent



```
POST https://connect.mindcloud.co/v2/universal/apps/ipregistry/actions/parse-origin-user-agent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ipregistry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ipregistry/actions/parse-origin-user-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ipregistry/actions/parse-origin-user-agent/run', {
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
      "device": {
        "brand": "string",
        "name": "Ava Chen",
        "type": "string"
      },
      "engine": {
        "name": "Ava Chen",
        "type": "string",
        "version": "string",
        "version_major": "string"
      },
      "header": "string",
      "name": "Ava Chen",
      "os": {
        "name": "Ava Chen",
        "type": "string"
      },
      "type": "string",
      "version": "string",
      "version_major": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `device` | object |  |
| `device.brand` | string |  |
| `device.name` | string |  |
| `device.type` | string |  |
| `engine` | object |  |
| `engine.name` | string |  |
| `engine.type` | string |  |
| `engine.version` | string |  |
| `engine.version_major` | string |  |
| `header` | string |  |
| `name` | string |  |
| `os` | object |  |
| `os.name` | string |  |
| `os.type` | string |  |
| `type` | string |  |
| `version` | string |  |
| `version_major` | string |  |

## Native endpoint

Through the native Ipregistry API, this operation is `GET /user_agent` (base URL `https://api.ipregistry.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/parse-origin-user-agent.md) for the provider-specific parameters and requirements.

