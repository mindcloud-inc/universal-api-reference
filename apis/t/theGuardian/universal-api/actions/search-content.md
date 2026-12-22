# The Guardian: Search Content

Finds content in The Guardian with optional search filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/theGuardian/actions/search-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a The Guardian `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theGuardian/actions/search-content/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/theGuardian/actions/search-content/run', {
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
| `fromDate` | string | no | Return content published on or after this date. |
| `q` | string | no | Free-text query string used to search Guardian content. |
| `section` | string | no | Filter results to one or more Guardian sections. |
| `showBlocks` | string | no | Block expansion mode for each returned item. |
| `showElements` | string | no | When true, include element data in each result. |
| `showFields` | string | no | Comma-separated content field names to expand in each result. |
| `showReferences` | string | no | Reference expansion mode for each returned item. |
| `showSection` | string | no | When true, include section information in each result. |
| `showTags` | string | no | Tag expansion mode for each returned item. |
| `tag` | string | no | Filter results to one or more Guardian tags. |
| `toDate` | string | no | Return content published on or before this date. |
| `useDate` | string | no | Date field Guardian should use when applying from/to date filters. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiUrl": "https://example.com",
      "fields": {
        "headline": "string",
        "trailText": "string"
      },
      "id": "string",
      "isHosted": true,
      "pillarId": "string",
      "pillarName": "Ava Chen",
      "sectionId": "string",
      "sectionName": "Ava Chen",
      "type": "string",
      "webPublicationDate": "string",
      "webTitle": "string",
      "webUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiUrl` | string |  |
| `fields` | object |  |
| `fields.headline` | string |  |
| `fields.trailText` | string |  |
| `id` | string |  |
| `isHosted` | boolean |  |
| `pillarId` | string |  |
| `pillarName` | string |  |
| `sectionId` | string |  |
| `sectionName` | string |  |
| `type` | string |  |
| `webPublicationDate` | string |  |
| `webTitle` | string |  |
| `webUrl` | string |  |

## Native endpoint

Through the native The Guardian API, this operation is `GET /search` (base URL `https://content.guardianapis.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-content.md) for the provider-specific parameters and requirements.

