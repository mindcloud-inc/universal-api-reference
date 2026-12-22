# Centers for Disease Control and Prevention: Search Media

Finds media in CDC Content Services.

```
POST https://connect.mindcloud.co/v2/universal/apps/centersForDiseaseControlAndPrevention/actions/search-media/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Centers for Disease Control and Prevention `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centersForDiseaseControlAndPrevention/actions/search-media/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/centersForDiseaseControlAndPrevention/actions/search-media/run', {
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
| `audience` | string | no | Filter media by audience. |
| `languageName` | string | no | Comma-separated language names. |
| `mediaTypes` | string | no | Comma-separated media type names. |
| `nameContains` | string | no | Return media whose name contains this text. |
| `q` | string | no | Searches topic, name, and description. |
| `sourceAcronym` | string | no | Filter media by source acronym, such as CDC. |
| `topic` | string | no | Filter media by topic name. |
| `topicIds` | string | no | Comma-separated sub-topic IDs. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields` | string | no | Comma-separated first-level fields to return. Defaults to a compact useful media summary. Default: `id,name,description,mediaType,language,source,sourceUrl,targetUrl,datePublished,dateModified,thumbnailUrl`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dateModified": "2026-05-07T12:00:00.000Z",
      "datePublished": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": 1,
      "language": {},
      "mediaType": "string",
      "name": "Ava Chen",
      "source": {},
      "sourceUrl": "https://example.com",
      "tags": [
        {}
      ],
      "targetUrl": "https://example.com",
      "thumbnailUrl": "https://example.com",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateModified` | date |  |
| `datePublished` | date |  |
| `description` | string |  |
| `id` | number |  |
| `language` | object |  |
| `mediaType` | string |  |
| `name` | string |  |
| `source` | object |  |
| `sourceUrl` | string |  |
| `tags` | array<object> |  |
| `targetUrl` | string |  |
| `thumbnailUrl` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Centers for Disease Control and Prevention API, this operation is `GET /v2/resources/media` (base URL `https://tools.cdc.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-media.md) for the provider-specific parameters and requirements.

