# Are.na: Get Connection

Retrieves a connection by ID from Are.na.

```
POST https://connect.mindcloud.co/v2/universal/apps/are-na/actions/get-connection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Are.na `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/are-na/actions/get-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/are-na/actions/get-connection/run', {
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
| `id` | string | no | Are.na connection ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channel": {},
      "connectable": {},
      "created_at": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "position": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channel` | object |  |
| `connectable` | object |  |
| `created_at` | date |  |
| `id` | number |  |
| `position` | number |  |

## Native endpoint

Through the native Are.na API, this operation is `GET connections/:id` (base URL `https://api.are.na/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-connection.md) for the provider-specific parameters and requirements.

