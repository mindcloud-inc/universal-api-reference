# Pingdom: List Maintenance Windows



```
POST https://connect.mindcloud.co/v2/universal/apps/pingdom/actions/list-maintenance-windows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pingdom `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pingdom/actions/list-maintenance-windows/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pingdom/actions/list-maintenance-windows/run', {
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
| `orderBy` | string | no | Order by the selected maintenance field. |
| `order` | string | no | Sort direction. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "checks": {},
      "dayofweekinmonth": 1,
      "description": "string",
      "duration": 1,
      "durationunit": "string",
      "effectiveto": 1,
      "from": 1,
      "id": 1,
      "recurrencetype": "string",
      "repeatevery": 1,
      "to": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checks` | object |  |
| `dayofweekinmonth` | number |  |
| `description` | string |  |
| `duration` | number |  |
| `durationunit` | string |  |
| `effectiveto` | number |  |
| `from` | number |  |
| `id` | number |  |
| `recurrencetype` | string |  |
| `repeatevery` | number |  |
| `to` | number |  |

## Native endpoint

Through the native Pingdom API, this operation is `GET /maintenance` (base URL `https://api.pingdom.com/api/3.1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-maintenance-windows.md) for the provider-specific parameters and requirements.

