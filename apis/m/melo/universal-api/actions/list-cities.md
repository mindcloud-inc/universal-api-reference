# Melo: List Cities

Retrieves cities from Melo matching the provided criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/melo/actions/list-cities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Melo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/melo/actions/list-cities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/melo/actions/list-cities/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Collection page number. Default: `1`. |
| `name` | string | no | Filter by city name. |
| `zipcode` | string | no | Filter by zipcode. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "article": "string",
      "cityParent": {},
      "department": "string",
      "insee": "string",
      "latitude": 1,
      "libelle": "string",
      "longitude": 1,
      "name": "Ava Chen",
      "originalName": "Ava Chen",
      "zipcode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `article` | string |  |
| `cityParent` | object |  |
| `department` | string |  |
| `insee` | string |  |
| `latitude` | number |  |
| `libelle` | string |  |
| `longitude` | number |  |
| `name` | string |  |
| `originalName` | string |  |
| `zipcode` | string |  |

## Native endpoint

Through the native Melo API, this operation is `GET /cities` (base URL `https://preprod-api.notif.immo`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-cities.md) for the provider-specific parameters and requirements.

