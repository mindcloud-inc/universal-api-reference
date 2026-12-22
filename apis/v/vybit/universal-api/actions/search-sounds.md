# Vybit: Search Sounds



```
POST https://connect.mindcloud.co/v2/universal/apps/vybit/actions/search-sounds/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vybit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vybit/actions/search-sounds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vybit/actions/search-sounds/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Maximum number of records to return |
| `offset` | number | no | Number of records to skip for pagination |
| `search` | string | no | Search query for sound name or description |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "key": "string",
      "meta": {},
      "name": "Ava Chen",
      "proxyUrl": "https://example.com",
      "status": "string",
      "type": "string",
      "vybitKey": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `key` | string |  |
| `meta` | object |  |
| `name` | string |  |
| `proxyUrl` | string |  |
| `status` | string |  |
| `type` | string |  |
| `vybitKey` | string |  |

## Native endpoint

Through the native Vybit API, this operation is `GET /sounds` (base URL `https://api.vybit.net/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-sounds.md) for the provider-specific parameters and requirements.

