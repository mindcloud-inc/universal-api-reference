# Google Mail: Get Vacation Settings

Retrieves vacation responder settings from Gmail.

```
POST https://connect.mindcloud.co/v2/universal/apps/gmail/actions/get-vacation-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Mail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gmail/actions/get-vacation-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gmail/actions/get-vacation-settings/run', {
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
      "enableAutoReply": true,
      "endTime": "2026-05-07T12:00:00.000Z",
      "responseBodyPlainText": "string",
      "responseSubject": "string",
      "startTime": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `enableAutoReply` | boolean |  |
| `endTime` | date |  |
| `responseBodyPlainText` | string |  |
| `responseSubject` | string |  |
| `startTime` | date |  |

## Native endpoint

Through the native Google Mail API, this operation is `GET /settings/vacation` (base URL `https://gmail.googleapis.com/gmail/v1/users/:userId`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-vacation-settings.md) for the provider-specific parameters and requirements.

