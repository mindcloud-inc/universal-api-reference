# Polaria: Create Post

Creates a new post in Polaria.

```
POST https://connect.mindcloud.co/v2/universal/apps/polaria/actions/create-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Polaria `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/polaria/actions/create-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "title": "string",
    "content": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/polaria/actions/create-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "title": "string",
      "content": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | yes |  |
| `content` | string | yes |  |
| `status` | string | no |  |
| `cannedResponse` | boolean | no |  |
| `faqCategoryId` | number | no |  |
| `widgets[]` | array<string> | no |  |
| `language` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "externalId": "string",
      "faqCategoryId": 1,
      "format": "string",
      "id": 1,
      "slug": "string",
      "status": "string",
      "title": "string",
      "translations": [
        {}
      ],
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "widgets": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `externalId` | string |  |
| `faqCategoryId` | number |  |
| `format` | string |  |
| `id` | number |  |
| `slug` | string |  |
| `status` | string |  |
| `title` | string |  |
| `translations` | array<object> |  |
| `updatedAt` | date |  |
| `widgets` | array<string> |  |

## Native endpoint

Through the native Polaria API, this operation is `POST /faqs` (base URL `https://app.polaria.ai/rest/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-post.md) for the provider-specific parameters and requirements.

