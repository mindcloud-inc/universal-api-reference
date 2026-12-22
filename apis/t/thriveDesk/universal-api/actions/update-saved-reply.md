# ThriveDesk: Update Saved Reply



```
POST https://connect.mindcloud.co/v2/universal/apps/thriveDesk/actions/update-saved-reply/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ThriveDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thriveDesk/actions/update-saved-reply/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "savedReplyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/thriveDesk/actions/update-saved-reply/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "savedReplyId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `savedReplyId` | string | yes | The saved reply ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "data": {},
      "folder_id": "string",
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | Saved reply content when returned. |
| `data` | object | Raw saved reply payload. |
| `folder_id` | string | Saved reply folder identifier when returned. |
| `id` | string | Saved reply identifier. |
| `name` | string | Saved reply name when returned. |

## Native endpoint

Through the native ThriveDesk API, this operation is `PUT /v1/saved-replies/{{savedReplyId}}` (base URL `https://api.thrivedesk.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-saved-reply.md) for the provider-specific parameters and requirements.

