# BotHelp: List Subscribers

Retrieves subscriber records from BotHelp.

```
POST https://connect.mindcloud.co/v2/universal/apps/botHelp/actions/list-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BotHelp `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botHelp/actions/list-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botHelp/actions/list-subscribers/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | no | Filter subscribers by email. |
| `phone` | string | no | Filter subscribers by phone. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `after` | number | no | Subscriber pagination cursor by ID. |
| `createdAtAfter` | number | no | Return subscribers created after this Unix timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channelName": "Ava Chen",
      "channelType": "string",
      "createdAt": 1,
      "cuid": "string",
      "email": "ava@example.com",
      "id": 1,
      "name": "Ava Chen",
      "phone": "string",
      "subscribed": true,
      "tags": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channelName` | string | Channel name. |
| `channelType` | string | Channel type. |
| `createdAt` | number | Subscriber creation timestamp. |
| `cuid` | string | Subscriber CUID. |
| `email` | string | Subscriber email. |
| `id` | number | Subscriber ID. |
| `name` | string | Subscriber name. |
| `phone` | string | Subscriber phone. |
| `subscribed` | boolean | Whether the person is subscribed. |
| `tags` | array<string> | Subscriber tags. |

## Native endpoint

Through the native BotHelp API, this operation is `GET /v1/subscribers/` (base URL `https://api.bothelp.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subscribers.md) for the provider-specific parameters and requirements.

