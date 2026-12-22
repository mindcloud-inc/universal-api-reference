# Vestaboard: Get Transition

Retrieves transition settings from Vestaboard.

```
POST https://connect.mindcloud.co/v2/universal/apps/vestaboard/actions/get-transition/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vestaboard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vestaboard/actions/get-transition/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vestaboard/actions/get-transition/run', {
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
      "transition": "string",
      "transitionSpeed": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `transition` | string | Current transition style for the device. |
| `transitionSpeed` | string | Current transition speed for the device. |

## Native endpoint

Through the native Vestaboard API, this operation is `GET /transition` (base URL `https://cloud.vestaboard.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transition.md) for the provider-specific parameters and requirements.

