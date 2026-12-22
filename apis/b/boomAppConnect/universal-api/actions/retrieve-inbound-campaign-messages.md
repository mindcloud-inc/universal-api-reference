# boomApp Connect: Retrieve Inbound Campaign Messages

Retrieves inbound campaign messages from boomApp Connect.

```
POST https://connect.mindcloud.co/v2/universal/apps/boomAppConnect/actions/retrieve-inbound-campaign-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a boomApp Connect `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boomAppConnect/actions/retrieve-inbound-campaign-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boomAppConnect/actions/retrieve-inbound-campaign-messages/run', {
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
| `after_ref` | number | no | Return inbound messages on or after this inbound reference. |
| `from` | string | no | Filter by sender number. |
| `after` | string | no | Return inbound messages on or after this datetime. |
| `before` | string | no | Return inbound messages on or before this datetime. |
| `to_inbound_number` | number | no | Filter by inbound campaign number. |
| `per_page` | number | no | Number of inbound messages per page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hasMore": true,
      "messages": {
        "createdAt": "string",
        "from": "string",
        "message": "string",
        "ref": 1,
        "toInboundNumber": "string"
      },
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hasMore` | boolean | Whether more pages are available. |
| `messages` | array<object> | Inbound campaign messages. |
| `messages.createdAt` | string | Message creation timestamp. |
| `messages.from` | string | Sender number. |
| `messages.message` | string | Inbound message content. |
| `messages.ref` | number | Inbound message reference. |
| `messages.toInboundNumber` | string | Inbound campaign number. |
| `status` | number | Response status code. |

## Native endpoint

Through the native boomApp Connect API, this operation is `GET /v1/get-inbound` (base URL `https://direct-api.apps.boomcomms.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-inbound-campaign-messages.md) for the provider-specific parameters and requirements.

