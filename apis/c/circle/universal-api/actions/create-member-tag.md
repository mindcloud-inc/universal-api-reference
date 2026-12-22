# Circle: Create Member Tag

Creates a new member tag in Circle.

```
POST https://connect.mindcloud.co/v2/universal/apps/circle/actions/create-member-tag/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Circle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/circle/actions/create-member-tag/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "displayFormat": "icon"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/circle/actions/create-member-tag/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "displayFormat": "icon"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Member tag name |
| `displayFormat` | list<string> | yes | Display format for the member tag (label or icon) One of: `icon`, `label`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customEmojiDarkUrl": "https://example.com",
      "customEmojiUrl": "https://example.com",
      "displayFormat": "string",
      "displayLocations": "string",
      "emoji": "string",
      "id": 1,
      "isBackgroundEnabled": true,
      "isPublic": true,
      "name": "Ava Chen",
      "taggedMembersCount": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string |  |
| `createdAt` | date |  |
| `customEmojiDarkUrl` | string |  |
| `customEmojiUrl` | string |  |
| `displayFormat` | string |  |
| `displayLocations` | string |  |
| `emoji` | string |  |
| `id` | number |  |
| `isBackgroundEnabled` | boolean |  |
| `isPublic` | boolean |  |
| `name` | string |  |
| `taggedMembersCount` | number |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Circle API, this operation is `POST /api/admin/v2/member_tags` (base URL `https://{{credentials.subdomain}}.circle.so`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-member-tag.md) for the provider-specific parameters and requirements.

