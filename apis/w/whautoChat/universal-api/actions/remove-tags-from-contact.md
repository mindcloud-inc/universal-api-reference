# WhautoChat: Remove Tags from Contact

Removes tags from a contact in WhautoChat.

```
POST https://connect.mindcloud.co/v2/universal/apps/whautoChat/actions/remove-tags-from-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WhautoChat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whautoChat/actions/remove-tags-from-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whautoChat/actions/remove-tags-from-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | string | yes | Contact unique ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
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
| `id` | string |  |
| `tags` | array<string> |  |

## Native endpoint

Through the native WhautoChat API, this operation is `POST /v1/contacts/{contactId}/tags/remove` (base URL `https://api.whauto.chat`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-tags-from-contact.md) for the provider-specific parameters and requirements.

