# Fish Audio: Get User Package

Retrieves current user package details from Fish Audio.

```
POST https://connect.mindcloud.co/v2/universal/apps/fishAudio/actions/get-user-package/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fish Audio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fishAudio/actions/get-user-package/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fishAudio/actions/get-user-package/run', {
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
      "balance": 1,
      "created_at": "2026-05-07T12:00:00.000Z",
      "finished_at": "2026-05-07T12:00:00.000Z",
      "total": 1,
      "type": "string",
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
| `balance` | number |  |
| `created_at` | date |  |
| `finished_at` | date |  |
| `total` | number |  |
| `type` | string |  |
| `updated_at` | date |  |
| `user_id` | string |  |

## Native endpoint

Through the native Fish Audio API, this operation is `GET /wallet/:user_id/package` (base URL `https://api.fish.audio`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-package.md) for the provider-specific parameters and requirements.

