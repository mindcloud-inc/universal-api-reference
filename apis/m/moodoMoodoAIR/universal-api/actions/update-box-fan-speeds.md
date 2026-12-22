# Moodo & Moodo AIR: Update Box Fan Speeds

Updates a Moodo box's individual fan speeds.

```
POST https://connect.mindcloud.co/v2/universal/apps/moodoMoodoAIR/actions/update-box-fan-speeds/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moodo & Moodo AIR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moodoMoodoAIR/actions/update-box-fan-speeds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moodoMoodoAIR/actions/update-box-fan-speeds/run', {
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
      "box": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `box` | object |  |

## Native endpoint

Through the native Moodo & Moodo AIR API, this operation is `PUT /boxes` (base URL `https://rest.moodo.co/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-box-fan-speeds.md) for the provider-specific parameters and requirements.

