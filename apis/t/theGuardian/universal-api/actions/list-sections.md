# The Guardian: List Sections

Finds matching sections in The Guardian.

```
POST https://connect.mindcloud.co/v2/universal/apps/theGuardian/actions/list-sections/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a The Guardian `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theGuardian/actions/list-sections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/theGuardian/actions/list-sections/run', {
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
| `q` | string | no | Return sections matching this query term. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiUrl": "https://example.com",
      "editions": {
        "apiUrl": "https://example.com",
        "code": "string",
        "id": "string",
        "webTitle": "string",
        "webUrl": "https://example.com"
      },
      "id": "string",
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
| `editions` | array<object> |  |
| `editions.apiUrl` | string |  |
| `editions.code` | string |  |
| `editions.id` | string |  |
| `editions.webTitle` | string |  |
| `editions.webUrl` | string |  |
| `id` | string |  |
| `webTitle` | string |  |
| `webUrl` | string |  |

## Native endpoint

Through the native The Guardian API, this operation is `GET /sections` (base URL `https://content.guardianapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sections.md) for the provider-specific parameters and requirements.

