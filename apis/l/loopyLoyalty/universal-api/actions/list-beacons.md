# Loopy Loyalty: List Beacons



```
POST https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/list-beacons/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loopy Loyalty `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/list-beacons/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/list-beacons/run', {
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
      "value": {
        "id": "string",
        "major": 1,
        "minor": 1,
        "name": "Ava Chen",
        "relevantText": "string",
        "uid": "string",
        "uuid": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value.id` | string | Beacon ID. |
| `value.major` | number | Beacon major value. |
| `value.minor` | number | Beacon minor value. |
| `value.name` | string | Beacon name. |
| `value.relevantText` | string | Lock-screen message shown when in range. |
| `value.uid` | string | Owner user ID. |
| `value.uuid` | string | Beacon UUID. |

## Native endpoint

Through the native Loopy Loyalty API, this operation is `GET /beacons` (base URL `https://api.loopyloyalty.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-beacons.md) for the provider-specific parameters and requirements.

