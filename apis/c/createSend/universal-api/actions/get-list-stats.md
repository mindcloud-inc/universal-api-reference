# CreateSend: Get List Stats

Retrieves list stats from CreateSend.

```
POST https://connect.mindcloud.co/v2/universal/apps/createSend/actions/get-list-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CreateSend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/createSend/actions/get-list-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/createSend/actions/get-list-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "TotalActiveSubscribers": 1,
      "Unsubscribes": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `TotalActiveSubscribers` | number | Count of active subscribers. |
| `Unsubscribes` | number | Count of unsubscribes. |

## Native endpoint

Through the native CreateSend API, this operation is `GET /lists/:listId/stats.json` (base URL `https://api.createsend.com/api/v3.3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-list-stats.md) for the provider-specific parameters and requirements.

