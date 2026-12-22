# Simplesat: Search Responses

Searches responses in Simplesat.

```
POST https://connect.mindcloud.co/v2/universal/apps/simplesat/actions/search-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Simplesat `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simplesat/actions/search-responses/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simplesat/actions/search-responses/run', {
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
| `pageSize` | number | no | The number of responses to return per page |
| `page` | number | no | The page number to return |
| `startDate` | string | no |  |
| `createdStartDate` | string | no |  |
| `endDate` | string | no |  |
| `createdEndDate` | string | no |  |
| `modifiedStartDate` | string | no |  |
| `modifiedEndDate` | string | no |  |
| `operator` | string | no |  |
| `filters[]` | array<object> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answers": [
        {}
      ],
      "created": "string",
      "customer": {},
      "id": 1,
      "ip_address": "string",
      "language": "string",
      "modified": "string",
      "source": "string",
      "survey": {},
      "tags": [
        "string"
      ],
      "team_members": [
        {}
      ],
      "ticket": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answers` | array<object> |  |
| `created` | string |  |
| `customer` | object |  |
| `id` | number |  |
| `ip_address` | string |  |
| `language` | string |  |
| `modified` | string |  |
| `source` | string |  |
| `survey` | object |  |
| `tags` | array<string> |  |
| `team_members` | array<object> |  |
| `ticket` | object |  |

## Native endpoint

Through the native Simplesat API, this operation is `POST /api/v1/responses/search` (base URL `https://api.simplesat.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-responses.md) for the provider-specific parameters and requirements.

