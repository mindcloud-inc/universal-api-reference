# Zenkit: Search Entries

Searches for items in Zenkit.

```
POST https://connect.mindcloud.co/v2/universal/apps/zenkit/actions/search-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zenkit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenkit/actions/search-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "excludeListEntryUUIDs[]": [
      "string"
    ],
    "includeRelatedListElements": true,
    "includeRelatedLists": true,
    "includeRelatedWorkspaces": true,
    "limit": 1,
    "preferredListIds[]": [
      "string"
    ],
    "query": "string",
    "searchInArchive": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zenkit/actions/search-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "excludeListEntryUUIDs[]": ["string"],
      "includeRelatedListElements": true,
      "includeRelatedLists": true,
      "includeRelatedWorkspaces": true,
      "limit": 1,
      "preferredListIds[]": ["string"],
      "query": "string",
      "searchInArchive": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `excludeListEntryUUIDs[]` | array<string> | yes | An array of list entry UUIDs to exclude from the search. |
| `includeRelatedListElements` | boolean | yes | If true, the result will include the list elements for the found entries. |
| `includeRelatedLists` | boolean | yes | If true, the result will include the lists where the entries were found. |
| `includeRelatedWorkspaces` | boolean | yes | If true, the result will include the workspaces where the entries were found. |
| `limit` | number | yes | The number of entries that will be returned. |
| `preferredListIds[]` | array<string> | yes | The IDs of the lists that should be searched first. |
| `query` | string | yes | The search string. |
| `searchInArchive` | boolean | yes | If true, deprecated entries will be searched. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "thereAreMoreResults": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `thereAreMoreResults` | boolean |  |

## Native endpoint

Through the native Zenkit API, this operation is `GET /entries/search` (base URL `https://zenkit.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-entries.md) for the provider-specific parameters and requirements.

