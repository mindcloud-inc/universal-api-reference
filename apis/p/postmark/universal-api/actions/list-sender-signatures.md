# Postmark: List Sender Signatures

Retrieves sender signatures from Postmark.

```
POST https://connect.mindcloud.co/v2/universal/apps/postmark/actions/list-sender-signatures/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postmark `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmark/actions/list-sender-signatures/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postmark/actions/list-sender-signatures/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "SenderSignatures": [
        [
          {}
        ]
      ],
      "TotalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `SenderSignatures[]` | array<object> |  |
| `SenderSignatures[].Confirmed` | boolean |  |
| `SenderSignatures[].Domain` | string |  |
| `SenderSignatures[].EmailAddress` | string |  |
| `SenderSignatures[].ID` | number |  |
| `SenderSignatures[].Name` | string |  |
| `SenderSignatures[].ReplyToEmailAddress` | string |  |
| `TotalCount` | number |  |

## Native endpoint

Through the native Postmark API, this operation is `GET /senders` (base URL `https://api.postmarkapp.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-sender-signatures.md) for the provider-specific parameters and requirements.

