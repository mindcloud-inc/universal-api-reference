# Recut URL Shortener: Create Branded Domain

Creates a branded domain in Recut URL Shortener.

```
POST https://connect.mindcloud.co/v2/universal/apps/recutURLShortener/actions/create-branded-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recut URL Shortener `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recutURLShortener/actions/create-branded-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "https://go.example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recutURLShortener/actions/create-branded-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "https://go.example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Branded domain to add Example: `https://go.example.com`. |
| `redirectRoot` | string | no | Redirect URL for the domain root Example: `https://example.com`. |
| `redirect404` | string | no | Redirect URL for 404 pages Example: `https://example.com/not-found`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": 1,
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | number |  |
| `id` | number |  |

## Native endpoint

Through the native Recut URL Shortener API, this operation is `POST /domain/add` (base URL `https://app.recut.in/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-branded-domain.md) for the provider-specific parameters and requirements.

