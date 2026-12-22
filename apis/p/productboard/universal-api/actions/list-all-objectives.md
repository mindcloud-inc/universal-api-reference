# Productboard: List All Objectives

Retrieves objectives from your Productboard workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/productboard/actions/list-all-objectives/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Productboard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productboard/actions/list-all-objectives/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productboard/actions/list-all-objectives/run', {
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
      "archived": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": "string",
      "level": "string",
      "links": {},
      "name": "Ava Chen",
      "owner": {},
      "parent": {},
      "state": "string",
      "status": {},
      "timeframe": {},
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `createdAt` | date |  |
| `description` | string |  |
| `id` | string |  |
| `level` | string |  |
| `links` | object |  |
| `name` | string |  |
| `owner` | object |  |
| `parent` | object |  |
| `state` | string |  |
| `status` | object |  |
| `timeframe` | object |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Productboard API, this operation is `GET /objectives` (base URL `https://api.productboard.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-objectives.md) for the provider-specific parameters and requirements.

