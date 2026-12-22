# Ontraport: List Messages

Retrieves a list of messages from Ontraport.

```
POST https://connect.mindcloud.co/v2/universal/apps/ontraport/actions/list-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ontraport `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ontraport/actions/list-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ontraport/actions/list-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "alias": "string",
      "attachIcs": "string",
      "autosave": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "dateLastPublished": "2026-05-07T12:00:00.000Z",
      "dlm": "2026-05-07T12:00:00.000Z",
      "from": "string",
      "id": "string",
      "isPublished": "string",
      "jsonData": "string",
      "lastAuto": "string",
      "lastSave": "string",
      "mcabuse": "string",
      "mcclicked": "string",
      "mcnotclicked": "string",
      "mcnotopened": "string",
      "mcopened": "string",
      "mcsent": "string",
      "mcunsub": "string",
      "messageBody": "string",
      "objectTypeId": "string",
      "oldResource": "string",
      "owner": "string",
      "plaintext": "string",
      "replyToEmail": "ava@example.com",
      "sendOutName": "Ava Chen",
      "sendTo": "string",
      "siteId": "string",
      "spamScore": "string",
      "subject": "string",
      "type": "string",
      "width": "string",
      "wordWrapCheckbox": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alias` | string |  |
| `attachIcs` | string |  |
| `autosave` | string |  |
| `date` | date |  |
| `dateLastPublished` | date |  |
| `dlm` | date |  |
| `from` | string |  |
| `id` | string |  |
| `isPublished` | string |  |
| `jsonData` | string |  |
| `lastAuto` | string |  |
| `lastSave` | string |  |
| `mcabuse` | string |  |
| `mcclicked` | string |  |
| `mcnotclicked` | string |  |
| `mcnotopened` | string |  |
| `mcopened` | string |  |
| `mcsent` | string |  |
| `mcunsub` | string |  |
| `messageBody` | string |  |
| `objectTypeId` | string |  |
| `oldResource` | string |  |
| `owner` | string |  |
| `plaintext` | string |  |
| `replyToEmail` | string |  |
| `sendOutName` | string |  |
| `sendTo` | string |  |
| `siteId` | string |  |
| `spamScore` | string |  |
| `subject` | string |  |
| `type` | string |  |
| `width` | string |  |
| `wordWrapCheckbox` | string |  |

## Native endpoint

Through the native Ontraport API, this operation is `GET /Messages` (base URL `https://api.ontraport.com/1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-messages.md) for the provider-specific parameters and requirements.

