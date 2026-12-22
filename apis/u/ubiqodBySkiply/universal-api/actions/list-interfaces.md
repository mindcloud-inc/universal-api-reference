# Ubiqod by Skiply: List Interfaces



```
POST https://connect.mindcloud.co/v2/universal/apps/ubiqodBySkiply/actions/list-interfaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ubiqod by Skiply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ubiqodBySkiply/actions/list-interfaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ubiqodBySkiply/actions/list-interfaces/run', {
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
      "id": "string",
      "interactionSubtype": "string",
      "interactionType": "string",
      "label": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Interface ID. |
| `interactionSubtype` | string | Interaction subtype. |
| `interactionType` | string | Interaction type. |
| `label` | string | Interface label. |

## Native endpoint

Through the native Ubiqod by Skiply API, this operation is `GET /interfaces` (base URL `https://api.ubiqod.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-interfaces.md) for the provider-specific parameters and requirements.

