# Freshsales Classic: Lookup Search

Finds lookup records in Freshsales Classic by query.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/lookup-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freshsales Classic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/lookup-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entities": "string",
    "f": "string",
    "q": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/lookup-search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entities": "string",
      "f": "string",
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
| `entities` | string | yes | Entity type to search, for example contact. |
| `f` | string | yes | Field to match during lookup search, for example email. |
| `q` | string | yes | Lookup text to search for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "id": "string",
      "name": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Lookup result email when present. |
| `id` | string | Lookup result ID. |
| `name` | string | Lookup result name. |
| `type` | string | Lookup result entity type. |

## Native endpoint

Through the native Freshsales Classic API, this operation is `GET /lookup` (base URL `https://{{credentials.bundleAlias}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-search.md) for the provider-specific parameters and requirements.

