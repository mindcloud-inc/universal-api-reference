# Casting42: Search Talent Media

Finds talent media in Casting42 by talent tag.

```
POST https://connect.mindcloud.co/v2/universal/apps/casting42/actions/search-talent-media/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Casting42 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/casting42/actions/search-talent-media/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "talentTags[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/casting42/actions/search-talent-media/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "talentTags[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `talentTags[]` | array<string> | yes | Array of talent tags to search media for. |
| `attachmentLabels[]` | array<number> | no | Optional array of attachment label IDs. |
| `mediaType` | string | no | Media type filter, such as audio_files. |
| `mediaLang` | string | no | Optional media language filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachmentLabel": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "filename": "Ava Chen",
      "tag": "string",
      "talentTag": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachmentLabel` | string | Attachment label. |
| `createdAt` | date | Attachment creation timestamp. |
| `filename` | string | Attachment filename. |
| `tag` | string | Attachment tag. |
| `talentTag` | string | Related talent tag. |
| `url` | string | Attachment download URL. |

## Native endpoint

Through the native Casting42 API, this operation is `POST /api/v2/talents/media/find` (base URL `https://casting42.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-talent-media.md) for the provider-specific parameters and requirements.

