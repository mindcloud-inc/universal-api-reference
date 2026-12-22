# Confluence: Update Blog Post

Updates an existing blog post in Confluence.

```
POST https://connect.mindcloud.co/v2/universal/apps/confluenceCloud/actions/update-blog-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Confluence `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/confluenceCloud/actions/update-blog-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cloudId": "string",
    "id": "string",
    "blogPostBodyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/confluenceCloud/actions/update-blog-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cloudId": "string",
      "id": "string",
      "blogPostBodyId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cloudId` | string | yes | Confluence site cloud ID. Run List Accessible Resources to find it. |
| `id` | string | yes | ID of the Confluence blog post. |
| `blogPostBodyId` | string | yes | Confluence requires the blog post ID in the request body as well as the path when updating a blog post. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authorId": "string",
      "body": {
        "storage": {
          "representation": "string",
          "value": "string"
        }
      },
      "createdAt": "string",
      "id": "string",
      "Links": {
        "base": "https://example.com",
        "editui": "https://example.com",
        "edituiv2": "https://example.com",
        "tinyui": "https://example.com",
        "webui": "https://example.com"
      },
      "spaceId": "string",
      "status": "string",
      "title": "string",
      "version": {
        "authorId": "string",
        "createdAt": "string",
        "message": {},
        "minorEdit": true,
        "ncsStepVersion": "string",
        "number": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authorId` | string |  |
| `body.storage.representation` | string |  |
| `body.storage.value` | string |  |
| `createdAt` | string |  |
| `id` | string |  |
| `Links.base` | string |  |
| `Links.editui` | string |  |
| `Links.edituiv2` | string |  |
| `Links.tinyui` | string |  |
| `Links.webui` | string |  |
| `spaceId` | string |  |
| `status` | string |  |
| `title` | string |  |
| `version.authorId` | string |  |
| `version.createdAt` | string |  |
| `version.message` | object |  |
| `version.minorEdit` | boolean |  |
| `version.ncsStepVersion` | string |  |
| `version.number` | number |  |

## Native endpoint

Through the native Confluence API, this operation is `PUT /ex/confluence/:cloudId/wiki/api/v2/blogposts/:id` (base URL `https://api.atlassian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-blog-post.md) for the provider-specific parameters and requirements.

