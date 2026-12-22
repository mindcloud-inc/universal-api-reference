# Cryptolens: Get Object Log

Retrieves object logs from Cryptolens.

```
POST https://connect.mindcloud.co/v2/universal/apps/cryptolens/actions/get-object-log/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cryptolens `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryptolens/actions/get-object-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cryptolens/actions/get-object-log/run', {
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
| `limit` | number | no | Maximum number of object log entries to return. |
| `startingAfter` | number | no | Cursor for object log entries after the given id. |
| `v` | string | no | Method version. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "events": [
        {}
      ],
      "message": "string",
      "result": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `events` | array<object> | List of object log entries returned by Get Object Log. |
| `message` | string | Message returned by Get Object Log. |
| `result` | number | Result code returned by Get Object Log. |

## Native endpoint

Through the native Cryptolens API, this operation is `GET /api/ai/GetObjectLog` (base URL `https://api.cryptolens.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-object-log.md) for the provider-specific parameters and requirements.

