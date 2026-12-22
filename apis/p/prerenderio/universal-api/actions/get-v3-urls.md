# Prerender.io: List Urls

Retrieves URLs from Prerender.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/get-v3-urls/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prerender.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/get-v3-urls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "limit": 1,
    "offset": 1,
    "wildcard": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/get-v3-urls/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "limit": 1,
      "offset": 1,
      "wildcard": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `adaptiveType` | string | no |  |
| `limit` | number | yes |  |
| `offset` | number | yes |  |
| `wildcard` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "urls": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `urls` | array<object> |  |

## Native endpoint

Through the native Prerender.io API, this operation is `GET /v3/urls` (base URL `https://api.prerender.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-v3-urls.md) for the provider-specific parameters and requirements.

