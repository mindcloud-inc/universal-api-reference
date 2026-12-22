# Tallyfy: List Tags

Retrieves tags from your Tallyfy organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/tallyfy/actions/list-tags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tallyfy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tallyfy/actions/list-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tallyfy/actions/list-tags/run', {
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
      "active_process": 1,
      "auto_generated": true,
      "color": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "deleted_at": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "template": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active_process` | number |  |
| `auto_generated` | boolean |  |
| `color` | string |  |
| `created_at` | date |  |
| `deleted_at` | date |  |
| `id` | string |  |
| `template` | number |  |
| `title` | string |  |

## Native endpoint

Through the native Tallyfy API, this operation is `GET /organizations/:org/tags` (base URL `https://api.tallyfy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tags.md) for the provider-specific parameters and requirements.

