# OpenPLZ: List German Districts by Federal State



```
POST https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/list-german-districts-by-federal-state/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenPLZ `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/list-german-districts-by-federal-state/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "09"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/list-german-districts-by-federal-state/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "09"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | string | yes | German federal state key, such as 09 for Bavaria. Default: `09`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "administrativeHeadquarters": "string",
      "federalState": {},
      "governmentRegion": {},
      "key": "string",
      "name": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `administrativeHeadquarters` | string |  |
| `federalState` | object |  |
| `governmentRegion` | object |  |
| `key` | string |  |
| `name` | string |  |
| `type` | string |  |

## Native endpoint

Through the native OpenPLZ API, this operation is `GET /de/FederalStates/{key}/Districts` (base URL `https://openplzapi.org`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-german-districts-by-federal-state.md) for the provider-specific parameters and requirements.

