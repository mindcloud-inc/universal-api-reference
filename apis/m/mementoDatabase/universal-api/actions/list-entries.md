# Memento Database: List Entries

Retrieves entries from a library in Memento Database.

```
POST https://connect.mindcloud.co/v2/universal/apps/mementoDatabase/actions/list-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Memento Database `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mementoDatabase/actions/list-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "libraryId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mementoDatabase/actions/list-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "libraryId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `libraryId` | list<string> | yes | The ID of the library. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Maximum number of entries to return. |
| `pageToken` | string | no | Page token returned by a previous list response. |
| `createdAfter` | string | no | Only return entries created after this ISO-8601 timestamp. |
| `updatedAfter` | string | no | Only return entries updated after this ISO-8601 timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entries": [
        {}
      ],
      "nextPageToken": "string",
      "revision": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entries` | array<object> |  |
| `nextPageToken` | string |  |
| `revision` | number |  |

## Native endpoint

Through the native Memento Database API, this operation is `GET /libraries/[:libraryId]/entries` (base URL `https://api.mementodatabase.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-entries.md) for the provider-specific parameters and requirements.

