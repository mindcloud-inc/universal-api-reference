# OpenPLZ: Full Text Search Liechtenstein



```
POST https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/full-text-search-liechtenstein/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenPLZ `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/full-text-search-liechtenstein/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchTerm": "9490 Vaduz"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/full-text-search-liechtenstein/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "searchTerm": "9490 Vaduz"
    },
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
| `searchTerm` | string | yes | Street name, postal code, or locality text to search for in Liechtenstein. Default: `9490 Vaduz`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "commune": {},
      "key": "string",
      "locality": "string",
      "name": "Ava Chen",
      "postalCode": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `commune` | object |  |
| `key` | string |  |
| `locality` | string |  |
| `name` | string |  |
| `postalCode` | string |  |
| `status` | string |  |

## Native endpoint

Through the native OpenPLZ API, this operation is `GET /li/FullTextSearch` (base URL `https://openplzapi.org`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/full-text-search-liechtenstein.md) for the provider-specific parameters and requirements.

