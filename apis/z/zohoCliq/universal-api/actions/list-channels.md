# Zoho Cliq: List Channels

Retrieves Zoho Cliq channels by filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/list-channels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Cliq `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/list-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/list-channels/run', {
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
| `name` | string | no | Filter channels by name. |
| `status` | string | no | Filter channels by status: created, pending, or archived. |
| `limit` | number | no | The number of channels to retrieve. Maximum 100. |
| `level` | string | no | Filter channels by level: organization, team, private, or external. |
| `modifiedBefore` | string | no | Only include channels whose last message was sent before this time. |
| `modifiedAfter` | string | no | Only include channels whose last message was sent after this time. |
| `createdBefore` | string | no | Only include channels created before this time. |
| `createdAfter` | string | no | Only include channels created after this time. |
| `channelIds` | string | no | Comma-separated channel IDs to retrieve. |
| `chatIds` | string | no | Comma-separated channel chat IDs to retrieve. |
| `teamIds` | string | no | Comma-separated team IDs whose channels should be retrieved. |
| `createdBy` | string | no | Filter channels by creator email or user ID. |
| `orderBy` | string | no | Sort channels by last modified or creation time. |
| `nextToken` | string | no | Use the next token from a previous response to retrieve the next channel page. |
| `syncToken` | string | no | Retrieve channels updated after the previous synced request. |
| `pinned` | boolean | no | When true, only pinned channels are returned. |
| `joined` | boolean | no | When true, only joined channels are returned. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channels": [
        {}
      ],
      "has_more": true,
      "next_token": "string",
      "sync_token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channels` | array<object> |  |
| `has_more` | boolean |  |
| `next_token` | string |  |
| `sync_token` | string |  |

## Native endpoint

Through the native Zoho Cliq API, this operation is `GET /channels` (base URL `https://cliq.zoho.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-channels.md) for the provider-specific parameters and requirements.

