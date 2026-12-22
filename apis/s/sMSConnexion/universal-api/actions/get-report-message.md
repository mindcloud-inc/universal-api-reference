# SMS Connexion: Get Report Message

Retrieves a single message report from SMS Connexion.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-report-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMS Connexion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-report-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "msgId": "4c5a6d39-65e8-4f22-a9c6-c5d3cbc0f8fe"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-report-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "msgId": "4c5a6d39-65e8-4f22-a9c6-c5d3cbc0f8fe"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `msgId` | string | yes | Message UUID. Example: `4c5a6d39-65e8-4f22-a9c6-c5d3cbc0f8fe`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channel": "string",
      "cost": 1,
      "countryIso": "string",
      "createdAt": "string",
      "data": {},
      "from": "string",
      "inQuietHours": true,
      "length": 1,
      "msgId": "string",
      "parts": 1,
      "source": "string",
      "status": "string",
      "statusCode": 1,
      "text": "string",
      "textAnalysis": {},
      "to": "string",
      "unicode": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channel` | string |  |
| `cost` | number |  |
| `countryIso` | string |  |
| `createdAt` | string |  |
| `data` | object |  |
| `from` | string |  |
| `inQuietHours` | boolean |  |
| `length` | number |  |
| `msgId` | string |  |
| `parts` | number |  |
| `source` | string |  |
| `status` | string |  |
| `statusCode` | number |  |
| `text` | string |  |
| `textAnalysis` | object |  |
| `to` | string |  |
| `unicode` | boolean |  |

## Native endpoint

Through the native SMS Connexion API, this operation is `GET /reports/single/:msgId` (base URL `https://api.sms.cx`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-report-message.md) for the provider-specific parameters and requirements.

