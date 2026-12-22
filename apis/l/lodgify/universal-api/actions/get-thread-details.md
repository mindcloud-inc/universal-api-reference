# Lodgify: Get Thread Details

Retrieves message thread details from Lodgify.

```
POST https://connect.mindcloud.co/v2/universal/apps/lodgify/actions/get-thread-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lodgify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lodgify/actions/get-thread-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "threadUid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lodgify/actions/get-thread-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "threadUid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `threadUid` | string | yes | Reservation thread UID from the booking details. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorMessage": {},
      "errorTitle": {},
      "guestEmail": "ava@example.com",
      "guestName": "Ava Chen",
      "isClosed": true,
      "isRead": true,
      "lastMessageDate": "string",
      "messages": [
        [
          "string"
        ]
      ],
      "threadUid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errorMessage` | object |  |
| `errorTitle` | object |  |
| `guestEmail` | string |  |
| `guestName` | string |  |
| `isClosed` | boolean |  |
| `isRead` | boolean |  |
| `lastMessageDate` | string |  |
| `messages[]` | array<string> |  |
| `threadUid` | string |  |

## Native endpoint

Through the native Lodgify API, this operation is `GET /v2/messaging/:threadUid` (base URL `https://api.lodgify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-thread-details.md) for the provider-specific parameters and requirements.

