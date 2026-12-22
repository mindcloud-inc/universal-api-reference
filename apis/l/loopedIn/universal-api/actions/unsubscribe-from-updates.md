# LoopedIn: Unsubscribe from Updates

Unsubscribes a user from updates in LoopedIn.

```
POST https://connect.mindcloud.co/v2/universal/apps/loopedIn/actions/unsubscribe-from-updates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LoopedIn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopedIn/actions/unsubscribe-from-updates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com",
    "workspace_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopedIn/actions/unsubscribe-from-updates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com",
      "workspace_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | The subscriber email address. |
| `workspace_id` | string | yes | The LoopedIn workspace ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "productGuid": "string",
      "success": true,
      "unsubscribed": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `productGuid` | string |  |
| `success` | boolean |  |
| `unsubscribed` | boolean |  |

## Native endpoint

Through the native LoopedIn API, this operation is `POST /updates/public-unsubscribe` (base URL `https://api.loopedin.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/unsubscribe-from-updates.md) for the provider-specific parameters and requirements.

