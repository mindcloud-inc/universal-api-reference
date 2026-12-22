# LightwaveRF Heating: List Heating Hierarchy

Retrieves the heating hierarchy from LightwaveRF Heating.

```
POST https://connect.mindcloud.co/v2/universal/apps/lightwaveRFHeating/actions/list-heating-hierarchy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LightwaveRF Heating `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightwaveRFHeating/actions/list-heating-hierarchy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightwaveRFHeating/actions/list-heating-hierarchy/run', {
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
      "devices": [
        {}
      ],
      "rooms": [
        {}
      ],
      "structures": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `devices` | array<object> | Hierarchy devices and heating features. |
| `rooms` | array<object> | Hierarchy rooms. |
| `structures` | array<object> | Hierarchy structures. |

## Native endpoint

Through the native LightwaveRF Heating API, this operation is `GET /v1/hierarchy` (base URL `https://publicapi.lightwaverf.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-heating-hierarchy.md) for the provider-specific parameters and requirements.

