# Stormboard: List Comments

Retrieves comments for an idea in Stormboard.

```
POST https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/list-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stormboard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/list-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ideaId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/list-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ideaId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `avatars` | number | no | Set to 1 to include user avatar data, or 0 to skip it. |
| `ideaId` | number | yes | Idea ID from a Stormboard idea record. |
| `order` | string | no | Sort comment order: asc or desc. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comments": [
        {
          "comment": "string",
          "created": "string",
          "id": 1,
          "user": {
            "id": 1,
            "name": "Ava Chen"
          }
        }
      ],
      "length": 1,
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comments` | array<object> |  |
| `comments[].comment` | string |  |
| `comments[].created` | string |  |
| `comments[].id` | number |  |
| `comments[].user` | object |  |
| `comments[].user.id` | number |  |
| `comments[].user.name` | string |  |
| `length` | number |  |
| `status` | number |  |

## Native endpoint

Through the native Stormboard API, this operation is `GET /ideas/:idea_id/comments` (base URL `https://api.stormboard.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-comments.md) for the provider-specific parameters and requirements.

