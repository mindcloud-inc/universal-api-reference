# Storyblok: Get Story by Slug

Retrieves a Storyblok story by slug.

```
POST https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-story-by-slug/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Storyblok `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-story-by-slug/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "storyId": "home"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-story-by-slug/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "storyId": "home"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `storyId` | string | yes | The story slug or ID to retrieve. Default: `home`. |
| `version` | string | no | Whether to read draft or published content. Default: `draft`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cv": 1,
      "links": [
        {}
      ],
      "rels": [
        {}
      ],
      "story": {
        "content": {
          "component": "string"
        },
        "full_slug": "string",
        "id": 1,
        "lang": "string",
        "name": "Ava Chen",
        "slug": "string",
        "tag_list": [
          "string"
        ],
        "uuid": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cv` | number | The cache version. |
| `links` | array<object> | Resolved links returned by Storyblok. |
| `rels` | array<object> | Resolved relations returned by Storyblok. |
| `story` | object | The requested story. |
| `story.content` | object | The story content payload. |
| `story.content.component` | string | The root component name. |
| `story.full_slug` | string | The full story slug. |
| `story.id` | number | The story ID. |
| `story.lang` | string | The story language. |
| `story.name` | string | The story name. |
| `story.slug` | string | The story slug. |
| `story.tag_list` | array<string> | Tags assigned to the story. |
| `story.uuid` | string | The story UUID. |

## Native endpoint

Through the native Storyblok API, this operation is `GET /stories/:storyId` (base URL `https://api.storyblok.com/v2/cdn`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-story-by-slug.md) for the provider-specific parameters and requirements.

