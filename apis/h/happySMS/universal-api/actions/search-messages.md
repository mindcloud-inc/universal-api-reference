# Happy SMS: Search Messages



```
POST https://connect.mindcloud.co/v2/universal/apps/happySMS/actions/search-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Happy SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/happySMS/actions/search-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fullText": "+687999999"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/happySMS/actions/search-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fullText": "+687999999"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Zero-based page number. |
| `limit` | number | no | Maximum number of messages to return. |
| `fullText` | string | yes | Required text to search across messages. Default: `+687999999`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sort` | string | no | Sort expression such as lastStatusDate;DESC. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "data": [
        {
          "anonymized": true,
          "externalId": "string",
          "from": "string",
          "id": 1,
          "lastStatus": "string",
          "lastStatusDate": "string",
          "message": "string",
          "priority": "string",
          "sender": "string",
          "smsCreditUsed": 1,
          "statusMessage": "string",
          "to": "string"
        }
      ],
      "listInfoMessages": [
        [
          "string"
        ]
      ],
      "listWarningMessages": [
        [
          "string"
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Total number of matching messages. |
| `data[].anonymized` | boolean | Whether the SMS has been anonymized. |
| `data[].externalId` | string | Caller-defined external identifier. |
| `data[].from` | string | Sender phone number. |
| `data[].id` | number | Unique SMS identifier. |
| `data[].lastStatus` | string | Latest message status. |
| `data[].lastStatusDate` | string | Timestamp of the latest status change. |
| `data[].message` | string | SMS body content. |
| `data[].priority` | string | SMS priority. |
| `data[].sender` | string | Origin channel of the SMS. |
| `data[].smsCreditUsed` | number | SMS credits consumed. |
| `data[].statusMessage` | string | Status detail when an error occurs. |
| `data[].to` | string | Recipient phone number. |
| `listInfoMessages[]` | array<string> | Informational messages returned by the API. |
| `listWarningMessages[]` | array<string> | Warning messages returned by the API. |

## Native endpoint

Through the native Happy SMS API, this operation is `GET /api/v1/protected/domain/sms/messages/lookup` (base URL `https://www.api.nc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-messages.md) for the provider-specific parameters and requirements.

