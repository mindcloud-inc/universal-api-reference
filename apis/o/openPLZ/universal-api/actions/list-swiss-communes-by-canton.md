# OpenPLZ: List Swiss Communes by Canton



```
POST https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/list-swiss-communes-by-canton/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenPLZ `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/list-swiss-communes-by-canton/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "19"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/list-swiss-communes-by-canton/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "19"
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
| `key` | string | yes | Swiss canton key. Default: `19`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canton": {},
      "district": {},
      "historicalCode": "string",
      "key": "string",
      "name": "Ava Chen",
      "shortName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canton` | object |  |
| `district` | object |  |
| `historicalCode` | string |  |
| `key` | string |  |
| `name` | string |  |
| `shortName` | string |  |

## Native endpoint

Through the native OpenPLZ API, this operation is `GET /ch/Cantons/{key}/Communes` (base URL `https://openplzapi.org`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-swiss-communes-by-canton.md) for the provider-specific parameters and requirements.

