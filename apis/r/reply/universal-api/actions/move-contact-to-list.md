# Reply: Move Contact To List



```
POST https://connect.mindcloud.co/v2/universal/apps/reply/actions/move-contact-to-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reply/actions/move-contact-to-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactIds[]": [
      1
    ],
    "listIds[]": [
      1
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reply/actions/move-contact-to-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactIds[]": [1],
      "listIds[]": [1]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactIds[]` | array<number> | yes | Reply contact IDs to move. |
| `listIds[]` | array<number> | yes | Reply list IDs to receive the contacts. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Reply API returns.

## Native endpoint

Through the native Reply API, this operation is `POST /v1/Actions/moveContactsToLists` (base URL `https://api.reply.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/move-contact-to-list.md) for the provider-specific parameters and requirements.

