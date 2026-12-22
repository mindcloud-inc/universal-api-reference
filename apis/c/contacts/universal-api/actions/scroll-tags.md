# Contacts+: Scroll Tags

Retrieves tags from Contacts+ using a scroll cursor.

```
POST https://connect.mindcloud.co/v2/universal/apps/contacts/actions/scroll-tags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Contacts+ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contacts/actions/scroll-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contacts/actions/scroll-tags/run', {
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
| `size` | number | no | Maximum number of tags to return. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scrollCursor` | string | no | Cursor for the next page of tags. Leave blank for the first page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "etag": "string",
      "tagData": {
        "name": "Ava Chen"
      },
      "tagId": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date |  |
| `etag` | string |  |
| `tagData.name` | string |  |
| `tagId` | string |  |
| `updated` | date |  |

## Native endpoint

Through the native Contacts+ API, this operation is `POST /api/v1/tags.scroll` (base URL `https://api.contactsplus.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/scroll-tags.md) for the provider-specific parameters and requirements.

