# AWeber: Update Subscriber By ID

Updates an existing subscriber in AWeber.

```
POST https://connect.mindcloud.co/v2/universal/apps/aWeber/actions/update-subscriber-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AWeber `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aWeber/actions/update-subscriber-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string",
    "listId": "string",
    "subscriberId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aWeber/actions/update-subscriber-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string",
      "listId": "string",
      "subscriberId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes |  |
| `adTracking` | string | no |  |
| `customFields` | object | no |  |
| `email` | string | no |  |
| `lastFollowupMessageNumberSent` | number | no |  |
| `listId` | string | yes |  |
| `miscNotes` | string | no |  |
| `name` | string | no |  |
| `status` | string | no |  |
| `strictCustomFields` | string | no |  |
| `subscriberId` | string | yes |  |
| `tags` | object | no |  |
| `tags.add[]` | array<string> | no |  |
| `tags.remove[]` | array<string> | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AWeber API returns.

## Native endpoint

Through the native AWeber API, this operation is `PATCH /accounts/:accountId/lists/:listId/subscribers/:subscriberId` (base URL `https://api.aweber.com/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-subscriber-by-id.md) for the provider-specific parameters and requirements.

