# Freshsales Classic: Search

Finds records in Freshsales Classic by query.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freshsales Classic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "include": "string",
    "q": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "include": "string",
      "q": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `include` | string | yes | Entity types to include in the search, for example contact, sales_account, deal, or user. |
| `page` | number | no | Page number to return. |
| `perPage` | number | no | Maximum number of results to return per page. |
| `q` | string | yes | Search text to look up in Freshsales Classic. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "id": "string",
      "isActive": true,
      "name": "Ava Chen",
      "type": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Search result email when available. |
| `id` | string | Search result ID. |
| `isActive` | boolean | Whether the matched user is active. |
| `name` | string | Search result name. |
| `type` | string | Freshsales entity type for the search result. |
| `uuid` | string | Freshsales UUID for the result when available. |

## Native endpoint

Through the native Freshsales Classic API, this operation is `GET /search` (base URL `https://{{credentials.bundleAlias}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search.md) for the provider-specific parameters and requirements.

