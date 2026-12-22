# Electricity Maps: Get Updated Since



```
POST https://connect.mindcloud.co/v2/universal/apps/electricityMaps/actions/get-updated-since/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Electricity Maps `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/electricityMaps/actions/get-updated-since/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "zone": "string",
    "since": "string",
    "start": "string",
    "end": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/electricityMaps/actions/get-updated-since/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "zone": "string",
      "since": "string",
      "start": "string",
      "end": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `zone` | string | yes |  |
| `since` | string | yes |  |
| `start` | string | yes |  |
| `end` | string | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Electricity Maps API returns.

## Native endpoint

Through the native Electricity Maps API, this operation is `GET /updated-since` (base URL `https://api.electricitymaps.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-updated-since.md) for the provider-specific parameters and requirements.

