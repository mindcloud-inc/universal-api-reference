# Vestaboard: Set Transition

Updates transition settings in Vestaboard.

```
POST https://connect.mindcloud.co/v2/universal/apps/vestaboard/actions/set-transition/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vestaboard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vestaboard/actions/set-transition/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transition": "classic",
    "transitionSpeed": "fast"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vestaboard/actions/set-transition/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transition": "classic",
      "transitionSpeed": "fast"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transition` | list | yes | Transition style to apply. One of: `classic`, `curtain`, `drift`, `wave`. |
| `transitionSpeed` | list | yes | Transition speed to apply. One of: `fast`, `gentle`. |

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
| `transition` | string | Updated transition style for the device. |
| `transitionSpeed` | string | Updated transition speed for the device. |

## Native endpoint

Through the native Vestaboard API, this operation is `PUT /transition` (base URL `https://cloud.vestaboard.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-transition.md) for the provider-specific parameters and requirements.

