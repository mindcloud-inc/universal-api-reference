# Zoho Desk: List Channels

Retrieve currently installed channels including `System`, `Channel Integration` and `Instant Messaging` channels.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/list-channels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Desk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/list-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/list-channels/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "acceptsReplies": true,
      "appName": {},
      "code": "string",
      "departmentId": {},
      "externalId": {},
      "mappedIntegration": {},
      "name": "Ava Chen",
      "photoURL": {},
      "replyConfig": {
        "acceptsAttachments": true,
        "contentTypes": [
          "string"
        ],
        "includeQuotedMessage": true,
        "updateRecords": true
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acceptsReplies` | boolean |  |
| `appName` | object |  |
| `code` | string |  |
| `departmentId` | object |  |
| `externalId` | object |  |
| `mappedIntegration` | object |  |
| `name` | string |  |
| `photoURL` | object |  |
| `replyConfig.acceptsAttachments` | boolean |  |
| `replyConfig.contentTypes[]` | string |  |
| `replyConfig.includeQuotedMessage` | boolean |  |
| `replyConfig.updateRecords` | boolean |  |
| `type` | string |  |

## Native endpoint

Through the native Zoho Desk API, this operation is `GET /channels` (base URL `https://desk.zoho.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-channels.md) for the provider-specific parameters and requirements.

