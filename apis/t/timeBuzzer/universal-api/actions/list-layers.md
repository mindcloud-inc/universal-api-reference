# timeBuzzer: List Layers



```
POST https://connect.mindcloud.co/v2/universal/apps/timeBuzzer/actions/list-layers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a timeBuzzer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeBuzzer/actions/list-layers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeBuzzer/actions/list-layers/run', {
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
      "child": 1,
      "id": 1,
      "index": 1,
      "name": "Ava Chen",
      "parent": 1,
      "template": 1,
      "visible": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `child` | number | Child layer ID when present. |
| `id` | number | Layer ID. |
| `index` | number | Layer ordering index. |
| `name` | string | Layer name. |
| `parent` | number | Parent layer ID when present. |
| `template` | number | Template ID. |
| `visible` | boolean | Whether the layer is visible. |

## Native endpoint

Through the native timeBuzzer API, this operation is `GET /open-api/layers` (base URL `https://my.timebuzzer.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-layers.md) for the provider-specific parameters and requirements.

