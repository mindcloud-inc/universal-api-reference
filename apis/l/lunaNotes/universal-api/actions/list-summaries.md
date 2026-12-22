# LunaNotes: List Summaries

Retrieves summaries from LunaNotes.

```
POST https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/list-summaries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LunaNotes `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/list-summaries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/list-summaries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `flagged` | boolean | no | Filter by moderation status. |
| `include` | string | no | Comma-separated list of related resources to include. |
| `slug` | string | no | Filter by slug using an exact match. |
| `transcriptId` | string | no | Filter by transcript ID. |
| `videoId` | string | no | Filter by video ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "faqs": [
        {}
      ],
      "flagged": true,
      "id": "string",
      "keywords": "string",
      "slug": "string",
      "text": "string",
      "title": "string",
      "transcript": {},
      "transcriptId": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "video": {},
      "videoId": "string",
      "views": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Creation timestamp |
| `description` | string | Summary description |
| `faqs` | array<object> | FAQs linked to this summary |
| `flagged` | boolean | Moderation flag |
| `id` | string | Unique identifier for the summary |
| `keywords` | string | Summary keywords |
| `slug` | string | Summary slug |
| `text` | string | Summary text |
| `title` | string | Summary title |
| `transcript` | object | Associated transcript object |
| `transcriptId` | string | Associated transcript ID |
| `updatedAt` | date | Last update timestamp |
| `video` | object | Associated video object |
| `videoId` | string | Associated video ID |
| `views` | number | View count |

## Native endpoint

Through the native LunaNotes API, this operation is `GET /v1/summaries` (base URL `https://api.lunanotes.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-summaries.md) for the provider-specific parameters and requirements.

