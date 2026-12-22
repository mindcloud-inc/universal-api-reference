# Podio: List Comments on Object

Retrieves comments on a Podio object.

```
POST https://connect.mindcloud.co/v2/universal/apps/podio/actions/list-comments-on-object/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Podio `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podio/actions/list-comments-on-object/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "item",
    "id": "12345"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/podio/actions/list-comments-on-object/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "item",
      "id": "12345"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | yes | The type of object to read comments from. Example: `item`. |
| `id` | string | yes | The ID of the object to read comments from. Example: `12345`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "commentId": 1,
      "createdBy": {},
      "createdOn": "2026-05-07T12:00:00.000Z",
      "createdVia": {},
      "embed": {},
      "embedFile": {},
      "externalId": "string",
      "files": [
        {}
      ],
      "grantedUsers": [
        {}
      ],
      "invitedUsers": [
        {}
      ],
      "isLiked": true,
      "lastEditOn": "2026-05-07T12:00:00.000Z",
      "likeCount": 1,
      "questions": [
        {}
      ],
      "ref": {},
      "richValue": "string",
      "rights": [
        "string"
      ],
      "user": {},
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `commentId` | number |  |
| `createdBy` | object |  |
| `createdOn` | date |  |
| `createdVia` | object |  |
| `embed` | object |  |
| `embedFile` | object |  |
| `externalId` | string |  |
| `files` | array<object> |  |
| `grantedUsers` | array<object> |  |
| `invitedUsers` | array<object> |  |
| `isLiked` | boolean |  |
| `lastEditOn` | date |  |
| `likeCount` | number |  |
| `questions` | array<object> |  |
| `ref` | object |  |
| `richValue` | string |  |
| `rights` | array<string> |  |
| `user` | object |  |
| `value` | string |  |

## Native endpoint

Through the native Podio API, this operation is `GET /comment/:type/:id/` (base URL `https://api.podio.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-comments-on-object.md) for the provider-specific parameters and requirements.

