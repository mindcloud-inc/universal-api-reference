# Hedy: List Highlights

Retrieves highlight records from Hedy.

```
POST https://connect.mindcloud.co/v2/universal/apps/hedy/actions/list-highlights/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hedy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hedy/actions/list-highlights/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hedy/actions/list-highlights/run', {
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
| `format` | string | no | Set to zapier to receive a flat array response suitable for Zapier triggers. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "highlightId": "string",
      "sessionId": "string",
      "timestamp": "2026-05-07T12:00:00.000Z",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `highlightId` | string |  |
| `sessionId` | string |  |
| `timestamp` | date |  |
| `title` | string |  |

## Native endpoint

Through the native Hedy API, this operation is `GET https://api.hedy.bot/highlights` (base URL `https://api.hedy.bot`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-highlights.md) for the provider-specific parameters and requirements.

