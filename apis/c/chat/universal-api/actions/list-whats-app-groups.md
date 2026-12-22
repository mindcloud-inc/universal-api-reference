# 2Chat: List WhatsApp Groups

Retrieves WhatsApp groups from 2Chat.

```
POST https://connect.mindcloud.co/v2/universal/apps/chat/actions/list-whats-app-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Chat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chat/actions/list-whats-app-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from_number": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chat/actions/list-whats-app-groups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from_number": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from_number` | string | yes | The WhatsApp number connected to 2Chat whose groups you want to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "channelIsOwner": true,
          "channelUuid": "string",
          "createdAt": "2026-05-07T12:00:00.000Z",
          "isMuted": true,
          "isReadOnly": true,
          "profilePicUrl": {},
          "size": 1,
          "updatedAt": "2026-05-07T12:00:00.000Z",
          "uuid": "string",
          "waCreatedAt": "2026-05-07T12:00:00.000Z",
          "waGroupId": "string",
          "waGroupName": "Ava Chen",
          "waOwnerId": "string",
          "waSubject": {}
        }
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].channelIsOwner` | boolean |  |
| `data[].channelUuid` | string |  |
| `data[].createdAt` | date |  |
| `data[].isMuted` | boolean |  |
| `data[].isReadOnly` | boolean |  |
| `data[].profilePicUrl` | object |  |
| `data[].size` | number |  |
| `data[].updatedAt` | date |  |
| `data[].uuid` | string |  |
| `data[].waCreatedAt` | date |  |
| `data[].waGroupId` | string |  |
| `data[].waGroupName` | string |  |
| `data[].waOwnerId` | string |  |
| `data[].waSubject` | object |  |
| `success` | boolean |  |

## Native endpoint

Through the native 2Chat API, this operation is `GET /whatsapp/groups/:from_number` (base URL `https://api.p.2chat.io/open`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-whats-app-groups.md) for the provider-specific parameters and requirements.

