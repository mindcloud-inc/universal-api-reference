# OpenPLZ: Search German Streets



```
POST https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/search-german-streets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenPLZ `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/search-german-streets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/search-german-streets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `name` | string | no | Street name or POSIX regular expression pattern. |
| `postalCode` | string | no | Postal code or POSIX regular expression pattern. |
| `locality` | string | no | Locality name or POSIX regular expression pattern. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "borough": "string",
      "federalState": {},
      "locality": "string",
      "municipality": {},
      "name": "Ava Chen",
      "postalCode": "string",
      "suburb": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `borough` | string |  |
| `federalState` | object |  |
| `locality` | string |  |
| `municipality` | object |  |
| `name` | string |  |
| `postalCode` | string |  |
| `suburb` | string |  |

## Native endpoint

Through the native OpenPLZ API, this operation is `GET /de/Streets` (base URL `https://openplzapi.org`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-german-streets.md) for the provider-specific parameters and requirements.

