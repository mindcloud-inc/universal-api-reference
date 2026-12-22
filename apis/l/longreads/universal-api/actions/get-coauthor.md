# Longreads: Get Coauthor

Retrieves a Longreads coauthor by nicename.

```
POST https://connect.mindcloud.co/v2/universal/apps/longreads/actions/get-coauthor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Longreads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/longreads/actions/get-coauthor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userNicename": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/longreads/actions/get-coauthor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userNicename": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userNicename` | string | yes | The coauthor nicename slug to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatar": {},
      "display_name": "Ava Chen",
      "id": 1,
      "link": "https://example.com",
      "slug": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatar` | object |  |
| `display_name` | string |  |
| `id` | number |  |
| `link` | string |  |
| `slug` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Longreads API, this operation is `GET /coauthors/v1/coauthors/{user_nicename}` (base URL `https://longreads.com/wp-json`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-coauthor.md) for the provider-specific parameters and requirements.

