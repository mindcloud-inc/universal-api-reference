# Giftbit: List Regions

Lists reward regions available in Giftbit.

```
POST https://connect.mindcloud.co/v2/universal/apps/giftbit/actions/list-regions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Giftbit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/giftbit/actions/list-regions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/giftbit/actions/list-regions/run', {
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
      "info": {},
      "regions": [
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
| `info` | object |  |
| `regions` | array<object> |  |

## Native endpoint

Through the native Giftbit API, this operation is `GET /regions` (base URL `https://api-testbed.giftbit.com/papi/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-regions.md) for the provider-specific parameters and requirements.

