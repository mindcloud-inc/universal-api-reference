# Google Mail: Get Label

Retrieves a Gmail label.

```
POST https://connect.mindcloud.co/v2/universal/apps/gmail/actions/get-label/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Mail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gmail/actions/get-label/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "labelId": "labels"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gmail/actions/get-label/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "labelId": "labels"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `labelId` | string | yes | hidden... Default: `labels`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": {
        "backgroundColor": "string",
        "textColor": "string"
      },
      "id": "string",
      "labelListVisibility": "string",
      "messageListVisibility": "string",
      "messagesTotal": 1,
      "messagesUnread": 1,
      "name": "Ava Chen",
      "threadsTotal": 1,
      "threadsUnread": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color.backgroundColor` | string |  |
| `color.textColor` | string |  |
| `id` | string |  |
| `labelListVisibility` | string |  |
| `messageListVisibility` | string |  |
| `messagesTotal` | number |  |
| `messagesUnread` | number |  |
| `name` | string |  |
| `threadsTotal` | number |  |
| `threadsUnread` | number |  |
| `type` | string |  |

## Native endpoint

Through the native Google Mail API, this operation is `GET /labels/:labelId` (base URL `https://gmail.googleapis.com/gmail/v1/users/:userId`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-label.md) for the provider-specific parameters and requirements.

