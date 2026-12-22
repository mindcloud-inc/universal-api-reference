# OpenPLZ: List Austrian Municipalities by Federal Province



```
POST https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/list-austrian-municipalities-by-federal-province/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenPLZ `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/list-austrian-municipalities-by-federal-province/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "3"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/list-austrian-municipalities-by-federal-province/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "3"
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
| `key` | string | yes | Austrian federal province key. Default: `3`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "district": {},
      "federalProvince": {},
      "key": "string",
      "multiplePostalCodes": true,
      "name": "Ava Chen",
      "postalCode": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `district` | object |  |
| `federalProvince` | object |  |
| `key` | string |  |
| `multiplePostalCodes` | boolean |  |
| `name` | string |  |
| `postalCode` | string |  |
| `status` | string |  |

## Native endpoint

Through the native OpenPLZ API, this operation is `GET /at/FederalProvinces/{key}/Municipalities` (base URL `https://openplzapi.org`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-austrian-municipalities-by-federal-province.md) for the provider-specific parameters and requirements.

