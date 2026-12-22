# Pencil Spaces: Get Session



```
POST https://connect.mindcloud.co/v2/universal/apps/pencilSpaces/actions/get-session/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pencil Spaces `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pencilSpaces/actions/get-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sessionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pencilSpaces/actions/get-session/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sessionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sessionId` | string | yes | The session to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attendees": [
        {}
      ],
      "recordings": [
        {}
      ],
      "sessionEndTime": "string",
      "sessionId": "string",
      "sessionStartTime": "string",
      "sessionStats": {},
      "sessionTitle": "string",
      "sessionVisibility": "string",
      "spaceId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attendees` | array<object> |  |
| `recordings` | array<object> |  |
| `sessionEndTime` | string |  |
| `sessionId` | string |  |
| `sessionStartTime` | string |  |
| `sessionStats` | object |  |
| `sessionTitle` | string |  |
| `sessionVisibility` | string |  |
| `spaceId` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Pencil Spaces API, this operation is `GET /analytics/sessions/:sessionId` (base URL `https://apis.pencilapp.com/public/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-session.md) for the provider-specific parameters and requirements.

