# Linkbreakers: List Links

Retrieves a list of links from Linkbreakers.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkbreakers/actions/list-links/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Linkbreakers `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkbreakers/actions/list-links/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkbreakers/actions/list-links/run', {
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
| `search` | string | no | Filter links by name or shortlink search. |
| `tags[]` | array<string> | no | Filter links by tags; matches links containing any provided tag. |
| `directoryId` | string | no | Filter links by one directory ID. |
| `includeAllDirectories` | boolean | no | Ignore the directory filter and return links from all directories. |
| `sortBy` | string | no | Field used to sort links. |
| `sortDirection` | string | no | Sort direction for list ordering. |
| `include[]` | array<string> | no | Related link resources to include in the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "links": [
        {
          "createdAt": "https://example.com",
          "destination": "https://example.com",
          "directoryId": "https://example.com",
          "entrypoint": "https://example.com",
          "eventCount": 1,
          "id": "https://example.com",
          "metadata": {},
          "name": "https://example.com",
          "shortlink": "https://example.com",
          "updatedAt": "https://example.com",
          "workspaceId": "https://example.com"
        }
      ],
      "nextPageToken": "string",
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `links` | array<object> | Page of shortened links. |
| `links[].createdAt` | string |  |
| `links[].destination` | string |  |
| `links[].directoryId` | string |  |
| `links[].entrypoint` | string |  |
| `links[].eventCount` | number |  |
| `links[].id` | string |  |
| `links[].metadata` | object |  |
| `links[].name` | string |  |
| `links[].shortlink` | string |  |
| `links[].updatedAt` | string |  |
| `links[].workspaceId` | string |  |
| `nextPageToken` | string |  |
| `totalCount` | number |  |

## Native endpoint

Through the native Linkbreakers API, this operation is `GET /v1/links` (base URL `https://api.linkbreakers.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-links.md) for the provider-specific parameters and requirements.

