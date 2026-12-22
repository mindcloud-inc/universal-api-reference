# Syften: List Items

Retrieves matching mention items from Syften.

```
POST https://connect.mindcloud.co/v2/universal/apps/syften/actions/list-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Syften `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/syften/actions/list-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/syften/actions/list-items/run', {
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
| `limit` | number | no | Maximum number of items to return |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filter": "string",
      "id": "string",
      "item": {},
      "matched_on": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filter` | string |  |
| `id` | string |  |
| `item` | object |  |
| `matched_on` | date |  |

## Native endpoint

Through the native Syften API, this operation is `POST /api/0.0/items/get` (base URL `https://syften.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-items.md) for the provider-specific parameters and requirements.

