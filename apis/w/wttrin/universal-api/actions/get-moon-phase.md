# wttr.in: Get Moon Phase

Retrieves the moon phase for a date from wttr.in.

```
POST https://connect.mindcloud.co/v2/universal/apps/wttrin/actions/get-moon-phase/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a wttr.in `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wttrin/actions/get-moon-phase/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "moonDate": "Moon@2026-04-30"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wttrin/actions/get-moon-phase/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "moonDate": "Moon@2026-04-30"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `moonDate` | string | yes | Moon phase path segment in wttr.in syntax, such as Moon@2026-04-30. Example: `Moon@2026-04-30`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<number> | UTF-8 byte values for the moon phase output. |
| `type` | string | Runtime buffer marker for the raw moon phase text response. |

## Native endpoint

Through the native wttr.in API, this operation is `GET /[:moonDate]` (base URL `https://wttr.in`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-moon-phase.md) for the provider-specific parameters and requirements.

