# Fish Audio: Get API Credit

Retrieves current API credit balance from Fish Audio.

```
POST https://connect.mindcloud.co/v2/universal/apps/fishAudio/actions/get-api-credit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fish Audio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fishAudio/actions/get-api-credit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fishAudio/actions/get-api-credit/run', {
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
| `checkFreeCredit` | boolean | no | When true, also returns free-credit availability. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "credit": "string",
      "has_free_credit": true,
      "has_phone_sha256": true,
      "updated_at": "2026-05-07T12:00:00.000Z",
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `created_at` | date |  |
| `credit` | string |  |
| `has_free_credit` | boolean |  |
| `has_phone_sha256` | boolean |  |
| `updated_at` | date |  |
| `user_id` | string |  |

## Native endpoint

Through the native Fish Audio API, this operation is `GET /wallet/:user_id/api-credit` (base URL `https://api.fish.audio`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-credit.md) for the provider-specific parameters and requirements.

