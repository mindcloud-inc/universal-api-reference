# Classe365: List Academic Sessions

Retrieves a list of academic sessions from Classe365.

```
POST https://connect.mindcloud.co/v2/universal/apps/classe365/actions/list-academic-sessions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Classe365 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classe365/actions/list-academic-sessions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/classe365/actions/list-academic-sessions/run', {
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
      "academicSessionId": "string",
      "academicSessionName": "Ava Chen",
      "endDate": "2026-05-07T12:00:00.000Z",
      "startDate": "2026-05-07T12:00:00.000Z",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `academicSessionId` | string |  |
| `academicSessionName` | string |  |
| `endDate` | date |  |
| `startDate` | date |  |
| `status` | string |  |

## Native endpoint

Through the native Classe365 API, this operation is `GET /rest/academicSessions` (base URL `https://{{credentials.username}}.classe365.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-academic-sessions.md) for the provider-specific parameters and requirements.

