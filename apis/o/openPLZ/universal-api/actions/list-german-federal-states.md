# OpenPLZ: List German Federal States



```
POST https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/list-german-federal-states/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenPLZ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/list-german-federal-states/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/list-german-federal-states/run', {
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
      "key": "string",
      "name": "Ava Chen",
      "seatOfGovernment": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `key` | string |  |
| `name` | string |  |
| `seatOfGovernment` | string |  |

## Native endpoint

Through the native OpenPLZ API, this operation is `GET /de/FederalStates` (base URL `https://openplzapi.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-german-federal-states.md) for the provider-specific parameters and requirements.

