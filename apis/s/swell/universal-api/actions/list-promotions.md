# Swell: List Promotions



```
POST https://connect.mindcloud.co/v2/universal/apps/swell/actions/list-promotions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Swell `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swell/actions/list-promotions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/swell/actions/list-promotions/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "currency": "string",
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "dateEnd": "2026-05-07T12:00:00.000Z",
      "dateStart": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "discounts": [
        {
          "type": "string",
          "valueFixed": 1,
          "valueType": "string"
        }
      ],
      "id": "string",
      "name": "Ava Chen",
      "useCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `currency` | string |  |
| `dateCreated` | date |  |
| `dateEnd` | date |  |
| `dateStart` | date |  |
| `description` | string |  |
| `discounts[].type` | string |  |
| `discounts[].valueFixed` | number |  |
| `discounts[].valueType` | string |  |
| `id` | string |  |
| `name` | string |  |
| `useCount` | number |  |

## Native endpoint

Through the native Swell API, this operation is `GET /promotions` (base URL `https://api.swell.store`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-promotions.md) for the provider-specific parameters and requirements.

