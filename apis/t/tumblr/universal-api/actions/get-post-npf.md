# Tumblr: Get Post (NPF)

Retrieves a Tumblr post using NPF.

```
POST https://connect.mindcloud.co/v2/universal/apps/tumblr/actions/get-post-npf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tumblr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tumblr/actions/get-post-npf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "blogIdentifier": "string",
    "postId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tumblr/actions/get-post-npf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "blogIdentifier": "string",
      "postId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `blogIdentifier` | string | yes | Any blog identifier. |
| `postId` | string | yes | The post ID to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blog": {
        "avatar": [
          {
            "height": 1,
            "url": "https://example.com",
            "width": 1
          }
        ],
        "canShowBadges": true,
        "description": "string",
        "name": "Ava Chen",
        "title": "string",
        "updated": 1,
        "url": "https://example.com",
        "uuid": "string"
      },
      "blogName": "Ava Chen",
      "canBlaze": true,
      "canIgnite": true,
      "canLike": true,
      "canMute": true,
      "canReblog": true,
      "canSendInMessage": true,
      "content": [
        {
          "subtype": "string",
          "text": "string",
          "type": "string"
        }
      ],
      "date": "string",
      "followed": true,
      "id": "string",
      "idString": "string",
      "interactabilityBlaze": "string",
      "interactabilityReblog": "string",
      "isBlazed": true,
      "isBlazePending": true,
      "isBlocksPostFormat": true,
      "liked": true,
      "muted": true,
      "muteEndTimestamp": 1,
      "noteCount": 1,
      "objectType": "string",
      "originalType": "string",
      "postUrl": "https://example.com",
      "reblogKey": "string",
      "recommendedColor": {},
      "recommendedSource": {},
      "shortUrl": "https://example.com",
      "shouldOpenInLegacy": true,
      "slug": "string",
      "state": "string",
      "summary": "string",
      "timestamp": 1,
      "tumblelogUuid": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blog.avatar[].height` | number |  |
| `blog.avatar[].url` | string |  |
| `blog.avatar[].width` | number |  |
| `blog.canShowBadges` | boolean |  |
| `blog.description` | string |  |
| `blog.name` | string |  |
| `blog.title` | string |  |
| `blog.updated` | number |  |
| `blog.url` | string |  |
| `blog.uuid` | string |  |
| `blogName` | string |  |
| `canBlaze` | boolean |  |
| `canIgnite` | boolean |  |
| `canLike` | boolean |  |
| `canMute` | boolean |  |
| `canReblog` | boolean |  |
| `canSendInMessage` | boolean |  |
| `content[].subtype` | string |  |
| `content[].text` | string |  |
| `content[].type` | string |  |
| `date` | string |  |
| `followed` | boolean |  |
| `id` | string |  |
| `idString` | string |  |
| `interactabilityBlaze` | string |  |
| `interactabilityReblog` | string |  |
| `isBlazed` | boolean |  |
| `isBlazePending` | boolean |  |
| `isBlocksPostFormat` | boolean |  |
| `liked` | boolean |  |
| `muted` | boolean |  |
| `muteEndTimestamp` | number |  |
| `noteCount` | number |  |
| `objectType` | string |  |
| `originalType` | string |  |
| `postUrl` | string |  |
| `reblogKey` | string |  |
| `recommendedColor` | object |  |
| `recommendedSource` | object |  |
| `shortUrl` | string |  |
| `shouldOpenInLegacy` | boolean |  |
| `slug` | string |  |
| `state` | string |  |
| `summary` | string |  |
| `timestamp` | number |  |
| `tumblelogUuid` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Tumblr API, this operation is `GET /v2/blog/:blogIdentifier/posts/:postId` (base URL `https://api.tumblr.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-post-npf.md) for the provider-specific parameters and requirements.

