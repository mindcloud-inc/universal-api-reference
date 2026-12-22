# Zoho Cliq: List Channel Threads

Retrieves threads from a Zoho Cliq channel.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/list-channel-threads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Cliq `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/list-channel-threads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/list-channel-threads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | string | yes | The ID of the channel whose threads should be retrieved. |
| `state` | string | no | Filter threads by follow state: followed, not_followed, or all. |
| `type` | string | no | Filter threads by status, such as open or closed. |
| `nextToken` | string | no | Use the next token from a previous response to retrieve the next thread page. |
| `limit` | number | no | The maximum number of threads to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "sync_token": "string",
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `sync_token` | string |  |
| `type` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Zoho Cliq API, this operation is `GET /channels/:channelId/threads` (base URL `https://cliq.zoho.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-channel-threads.md) for the provider-specific parameters and requirements.

