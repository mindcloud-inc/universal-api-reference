# Instapaper: Unarchive Bookmark



```
POST https://connect.mindcloud.co/v2/universal/apps/instapaper/actions/unarchive-bookmark/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instapaper `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instapaper/actions/unarchive-bookmark/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookmarkId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instapaper/actions/unarchive-bookmark/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bookmarkId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bookmarkId` | string | yes | The bookmark to move back to unread. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bookmarkId": 1,
      "description": "string",
      "hash": "string",
      "progress": 1,
      "progressTimestamp": 1,
      "title": "string",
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
| `bookmarkId` | number |  |
| `description` | string |  |
| `hash` | string |  |
| `progress` | number |  |
| `progressTimestamp` | number |  |
| `title` | string |  |
| `type` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Instapaper API, this operation is `POST /api/1/bookmarks/unarchive` (base URL `https://www.instapaper.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/unarchive-bookmark.md) for the provider-specific parameters and requirements.

